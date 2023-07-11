## Tuist Runbook
[![Tuist badge](https://img.shields.io/badge/Powered%20by-Tuist-blue)](https://tuist.io)


1. 일단 Tuist 설치 (참고: https://docs.tuist.io/tutorial/get-started/)
2. Tuist 폴더 아래에 공유한 `master.key` 파일을 두기. 파일은 디스코드에 공유함
<img width="807" alt="image" src="https://github.com/Nexters/keyme-iOS/assets/46271447/584571b2-7ce9-4900-ab12-bd5f9ecb2d40">

3. 프로젝트 루트폴더에서 아래 커맨드 실행
```
tuist generate
```
4. 프로젝트 빌드하고 에러 없는지 확인하기
5. 끝

## 보안 문제 없나요?
- `tuist generate`할 때마다 인증서를 `master.key` 파일로 암호/복호화하기 때문에 괜찮음. 대신 저 파일 유출되면 곤란해짐.

- **당연히 `master.key` 깃에 올리면 안됨..!(내가 ignore 시켜놓긴 함)**

### References
- https://www.youtube.com/watch?v=WGKp1EHcpME
- [Official document](https://docs.tuist.io/commands/signing/)
- [부스트캠프 - Tuist 알아보기](https://velog.io/@yy0867/%EB%B6%80%EC%8A%A4%ED%8A%B8%EC%BA%A0%ED%94%84-Tuist-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0)