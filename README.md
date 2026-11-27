# Docker 실습 예제

정적 웹 페이지를 Docker 컨테이너에서 띄우는 코알라 바이브코딩 스터디 예제입니다.

![Docker 실습 예제 화면](docs/실행화면.png)

## 실행

Docker와 Compose가 설치된 터미널에서 이 저장소의 폴더를 엽니다.

```bash
docker compose up -d --build --wait
```

브라우저에서 `http://127.0.0.1:18085`를 여세요. 서버에서 실행 중이면 SSH 터널을 연 뒤 같은 주소를 씁니다.

## 상태 확인

```bash
curl -fsS http://127.0.0.1:18085/healthz
docker compose ps
```

확인 / 응답 `ok`, 컨테이너 상태 `healthy`

## 종료

```bash
docker compose down
```

## 파일

| 파일 | 역할 |
| --- | --- |
| `Dockerfile` | 웹 페이지와 실행 환경을 이미지에 담습니다. |
| `compose.yaml` | 컨테이너 포트와 상태 검사 설정 |
| `public/` | 예제 화면과 상태 응답 |
| `.github/workflows/ci.yml` | 이미지 빌드와 상태 검사 |
| `LICENSE` | MIT 라이선스 |
