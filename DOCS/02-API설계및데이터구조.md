# API 설계 및 데이터 구조

## 사용 API: 기상청 단기예보 API

### 1. 초단기실황 (현재 날씨)
- **엔드포인트**: `http://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getUltraSrtNcst`
- **용도**: 현재 기온, 풍속, 습도, 강수량 등 실시간 데이터
- **호출 주기**: 매 10분마다 갱신

### 2. 초단기예보 (1시간 내)
- **엔드포인트**: `http://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getUltraSrtFcst`
- **용도**: 1~6시간 이내의 시간별 예보
- **호출 주기**: 매 10분마다 갱신

### 3. 단기예보 (5일)
- **엔드포인트**: `http://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getVilageFcst`
- **용도**: 3시간 간격 5일간의 예보
- **호출 주기**: 02, 05, 08, 11, 14, 17, 20, 23시

### 4. 중기예보 (7~10일)
- **엔드포인트**: `http://apis.data.go.kr/1360000/MidFcstInfoService/getMidFcst`
- **용도**: 7~10일간의 날씨 개황

## 좌표 변환 (WGS84 → 기상청 격자)
- 사용자의 위도/경도(WGS84)를 기상청 격자 좌표(nx, ny)로 변환해야 함
- 변환 공식은 `src/lib/coordinate.ts`에 구현

## 데이터 타입 정의

```typescript
// 위치 정보
interface Location {
  name: string;           // 지역명
  nx: number;             // 기상청 격자 x
  ny: number;             // 기상청 격자 y
  lat: number;            // 위도
  lng: number;            // 경도
}

// 현재 날씨
interface CurrentWeather {
  temperature: number;    // 기온 (°C)
  humidity: number;       // 습도 (%)
  windSpeed: number;      // 풍속 (m/s)
  windDirection: number;  // 풍향 (deg)
  precipitation: number;  // 1시간 강수량 (mm)
  precipitationType: number; // 강수 형태 (0:없음, 1:비, 2:비/눈, 3:눈, 4:소나기, 5:빗방울, 6:빗방울눈날림, 7:눈날림)
  skyCondition: number;   // 하늘상태 (1:맑음, 3:구름많음, 4:흐림)
  observedAt: string;     // 관측 시간
}

// 시간별 예보
interface HourlyForecast {
  time: string;           // 예보 시간 (HHMM)
  temperature: number;    // 기온
  skyCondition: number;   // 하늘상태
  precipitationProbability: number; // 강수확률
  precipitation: number;  // 강수량
}

// 일별 예보
interface DailyForecast {
  date: string;           // 날짜 (YYYYMMDD)
  maxTemp: number;        // 최고 기온
  minTemp: number;        // 최저 기온
  amSky: number;          // 오전 하늘상태
  pmSky: number;          // 오후 하늘상태
  amPrecipitation: number; // 오전 강수확률
  pmPrecipitation: number; // 오후 강수확률
}

// 날씨 상태 (통합)
type WeatherCondition = 'sunny' | 'cloudy' | 'overcast' | 'rain' | 'snow' | 'shower' | 'thunder';

// 즐겨찾기
interface Favorite {
  id: string;
  location: Location;
  order: number;
}
```

## API 에러 핸들링
- 기상청 API 응답 코드 처리 (00: 정상, 01: 어플리케이션 에러, 02: DB 에러, 03: NODATA, 04: HTTP 에러, 05: 서비스 연결 실패, 10: 잘못된 요청 파라미터, 11: 필수 요청 파라미터 없음, 12: 해당 오픈API 서비스가 없거나 폐기됨, 20: 서비스 접근 거부, 21: 일시적으로 사용할 수 없는 서비스 키, 22: 서비스 요청 제한 횟수 초과, 30: 등록되지 않은 서비스 키, 31: 기한 만료된 서비스 키, 32: 등록되지 않은 IP, 33: 서명되지 않은 호출)
- 재시도 로직: 최대 3회, 지수 백오프
- 오프라인 상태에서는 캐시된 데이터 표시
