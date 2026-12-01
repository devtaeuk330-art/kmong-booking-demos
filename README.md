# 예약 페이지 데모 3종

크몽 상담용 예약·주문 페이지 데모입니다. 세 페이지 모두 **가상 브랜드**로 만든 시연용이며, 실제 상호·손님 정보는 들어 있지 않습니다.

- 허브(목록): `/`
- 시간 예약형(모먼트 네일 스튜디오): `/time-booking/`
- 주문·픽업형(오후 디저트 & 커피): `/pickup-order/`
- 클래스·신청형(손끝 도자기 공방): `/class-apply/`

## 구성

| 경로 | 원본 파일 | 업종 |
| --- | --- | --- |
| `time-booking/index.html` | `01-time-booking.html` | 미용실·네일·속눈썹·PT |
| `pickup-order/index.html` | `02-pickup-order.html` | 카페·디저트·꽃집·반찬 |
| `class-apply/index.html` | `03-class-apply.html` | 원데이 클래스·공방·학원 |

각 HTML은 파일 하나로 완결됩니다(외부 라이브러리·이미지·폰트 없음). 데모 모드에서는 클릭 → 선택 → 신청 → 완료 화면까지 동작하지만 신청 내용은 저장되지 않습니다.

> 구글시트 접수용 `Code.gs`는 이 저장소에 올리지 않았습니다. 배포된 웹앱 URL은 템플릿의 `CONFIG.APPS_SCRIPT_URL`에 넣어 쓰시면 됩니다.

## 배포 · 수정 방법

GitHub Pages는 **`gh-pages` 브랜치 루트**를 배포 소스로 씁니다(현재 `main`과 내용 동일). `.nojekyll`로 Jekyll 처리를 건너뜁니다.

```
# 내용을 고칠 때
수정 → git commit → git push origin main
git push origin main:gh-pages   # 배포용 브랜치도 같은 내용으로
```

주소: https://devtaeuk330-art.github.io/kmong-booking-demos/

검색 노출을 막기 위해 각 페이지에 `noindex, nofollow`가 들어 있습니다.
