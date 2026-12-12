<h1 align="center">Manga Translator Engine</h1>
<p align="center"><strong>Windows · Companion installer</strong></p>

만화 번역용 Chrome 확장과 함께 사용하는 Windows 로컬 엔진의 설치 파일을 배포합니다. 브라우저 확장과 소스 코드는 이 저장소에 포함되지 않습니다.

## 설치 파일 받기

**[최신 릴리스 열기](https://github.com/yr99032536-hue/manga-translator-downloads/releases/latest)** · [이전 버전 보기](https://github.com/yr99032536-hue/manga-translator-downloads/releases)

릴리스의 **Assets**에서 `MangaTranslatorEngine-Setup.exe`를 받으세요. GitHub가 자동 생성하는 Source code 압축 파일에는 설치 프로그램이 들어 있지 않습니다.

| 파일 | 용도 |
|---|---|
| `MangaTranslatorEngine-Setup.exe` | Windows 엔진 설치 |
| `SHA256SUMS` | 다운로드한 파일의 체크섬 비교 |
| `release.json` | 릴리스 버전과 배포 정보 확인 |

## 다운로드 확인

설치 파일이 있는 폴더에서 PowerShell을 열어 아래 명령을 실행하세요. 출력된 해시를 같은 릴리스의 `SHA256SUMS`에서 설치 파일 이름 옆에 있는 값과 대조합니다.

```powershell
Get-FileHash -Algorithm SHA256 .\MangaTranslatorEngine-Setup.exe
```

이 배포본에는 사용자 계정 정보나 API 키가 들어 있지 않습니다.
