# PWA 설정 가이드

## PWA 구성

### 1. next-pwa 설정

**설치 패키지**:
```bash
npm install next-pwa
```

**next.config.js**:
```javascript
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
  disable: process.env.NODE_ENV === 'development',
  manifest: {
    // manifest.json 설정
  }
})

module.exports = withPWA({
  // 기존 Next.js 설정
})
```

### 2. manifest.json

**파일 위치**: `public/manifest.json`

**필수 필드**:
```json
{
  "name": "냥씨 - 귀여운 날씨",
  "short_name": "냥씨",
  "description": "귀엽고 발랄한 날씨 정보",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#F0F9FF",
  "theme_color": "#60A5FA",
  "orientation": "portrait",
  "scope": "/",
  "icons": [
    {
      "src": "/icons/icon-72x72.png",
      "sizes": "72x72",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-96x96.png",
      "sizes": "96x96",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-128x128.png",
      "sizes": "128x128",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-144x144.png",
      "sizes": "144x144",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-152x152.png",
      "sizes": "152x152",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-384x384.png",
      "sizes": "384x384",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

### 3. 아이콘 규격

| 크기 | 용도 |
|------|------|
| 72x72 | 안드로이드 아이콘 |
| 96x96 | 안드로이드 아이콘 |
| 128x128 | Chrome Web Store |
| 144x144 | Microsoft |
| 152x152 | iPad |
| 192x192 | 안드로이드 아이콘, 스플래시 화면 |
| 384x384 | 스플래시 화면 |
| 512x512 | 안드로이드 아이콘, 스플래시 화면 |

**디자인 컨셉**: 귀여운 고양이 캐릭터 + 날씨 요소 (해, 구름, 비)
- 파스텔톤 색상 사용
- 둥근 모서리
- 투명 배경 또는 파스텔 배경

### 4. Service Worker 전략

**Cache Strategies**:
1. **Stale-While-Revalidate (정적 자산)**
   - CSS, JS, 폰트, 아이콘
   - 캐시 우선, 백그라운드 업데이트

2. **Network First (API 데이터)**
   - 기상청 API 응답
   - 네트워크 실패 시 캐시된 데이터 반환
   - 캐시 만료: 10분 (초단기), 3시간 (단기)

3. **Cache First (이미지)**
   - 날씨 아이콘, 배경 이미지
   - 캐시 우선, 네트워크 폴백

### 5. 오프라인 지원

**오프라인 화면**:
- 귀여운 캐릭터 + "인터넷이 끊겼어요!" 메시지
- 마지막으로 본 날씨 정보 표시 (캐시된 데이터)
- 재연결 버튼

**백그라운드 동기화**:
- 온라인 복귀 시 자동 데이터 갱신
- 주기적 백그라운드 싱크 (1시간 간격)

### 6. 푸시 알림

**알림 유형**:
- 강수 알림: 비/눈 예보 시 푸시
- 일일 요약: 아침 8시 일일 날씨 요약
- 온도 변화: 급격한 온도 변화 시 알림

**푸시 구독**:
- 사용자가 허용한 경우에만 발송
- 설정에서 ON/OFF 가능

### 7. 설치 프롬프트

**브라우저 설치 유도**:
- 첫 방문 시 설치 배너 표시
- 하단 고정 배너 또는 FAB 버튼
- 설치 후 배너 숨김 (localStorage 저장)

**iOS 설치 안내**:
- Safari 공유 버튼 → "홈 화면에 추가" 안내
- 툴팁 또는 모달로 설명

### 8. 테스트 체크리스트

- [ ] Lighthouse PWA Audit 점수 90+ 달성
- [ ] 오프라인 상태에서 정상 동작
- [ ] 홈 화면 추가 정상 작동
- [ ] 스플래시 화면 정상 표시
- [ ] 푸시 알림 정상 수신
- [ ] Service Worker 등록/업데이트 확인
- [ ] 각종 브라우저 호환성 테스트 (Chrome, Safari, Samsung Internet)
