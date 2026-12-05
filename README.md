# TranslaCat 개발 문서

TranslaCat의 서비스별 설계·실행 규칙과 공통 개발 표준을 모았습니다.

- [공통 코딩 표준](repositories/shared/docs/coding-standard.md)
- [저장소별 문서](repositories/)

## 분리 서비스

- [TranslaCat Accountbook](https://github.com/KrumiChan/CatPjt-TranslaCat-accountbook)
- [TranslaCat Capture](https://github.com/KrumiChan/CatPjt-TranslaCat-capture)
- [TranslaCat Document](https://github.com/KrumiChan/CatPjt-TranslaCat-document)
- [TranslaCat Novel](https://github.com/KrumiChan/CatPjt-TranslaCat-novel)
- [TranslaCat TTS](https://github.com/KrumiChan/CatPjt-TranslaCat-tts)
- [TranslaCat Webtoon](https://github.com/KrumiChan/CatPjt-TranslaCat-webtoon)
- [TranslaCat Wordbook](https://github.com/KrumiChan/CatPjt-TranslaCat-wordbook)

기존 공개 API와 세션은 Core를 통해 유지합니다. 맥미니에서 서비스별 복원·재접속·계정 삭제를 확인했습니다. 운영 전환에는 대상 Linux amd64 12GB, 실제 Qwen 합성 및 TiDB·R2 검증을 사용합니다.
