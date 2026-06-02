# AACA\_FILE

### 사용 목적

> 파일 모듈

### 구조

aaca\_file : 파일 모듈\
최상위 패키지 : co.kr.aaca.file\
하위 패키지 설명\
/config : MultipartResolver, TempDir 설정 등, MultipartConfigElement\
/controller : 파일 업로드/다운로드 API (예: /files/upload)\
/service : 파일 처리 로직, MinIO 업로드 로직\
/storage : StorageStrategy 인터페이스, LocalStorageStrategy, MinioStorageStrategy, S3StorageStrategy\
/dto : FileUploadRequest, FileUploadResponse\
/entity : FileMetadata 등 저장/조회 모델\
/utils : Stream, Path, 파일명 처리 등, FileUtils, MimeTypeUtils\
/validator : MIME type 검사, 파일 크기 제한 등 검증 유틸

***

```
co.kr.aaca.file
├── config # MultipartResolver, MultipartConfigElement, Temp 디렉토리 설정 등
├── controller # 파일 업로드/다운로드 API (/files/upload, /files/download 등)
├── service # 파일 처리 로직 (메타데이터 저장, 전략 주입, 검증 로직 등)
├── storage
│   ├── StorageStrategy          # 인터페이스
│   ├── LocalStorageStrategy     # 로컬 파일 저장
│   ├── MinioStorageStrategy     # MinIO 저장소 처리
│   └── S3StorageStrategy        # AWS S3 저장소 처리 (옵션)
├── dto # FileUploadRequest,FileUploadResponse
├── entity # DB 저장 모델 (파일명, 크기, MIME 등)
├── utils # 파일 확장자 추출, 경로 정리 등, MIME 타입 검출, 매핑
├── validater # 용량 제한, 허용 확장자, MIME Type 검사 등
└── listener # 파일 업로드 후 로깅, 이벤트 발행, 백그라운드 처리 등

```
