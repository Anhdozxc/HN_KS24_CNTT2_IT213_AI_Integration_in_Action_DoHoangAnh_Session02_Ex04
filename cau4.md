# BÀI LÀM: THỰC HÀNH CẤU HÌNH — CÀI ĐẶT HYBRID AI RUNTIME

- **Học viên:** Đỗ Hoàng Anh
- **Mã lớp / MSV:** PTIT-HN-031
- **Môn học:** AI Integration in Action — Session 02
- **Bài tập:** Bài 4 — Cấu hình đa môi trường Hybrid AI (Ollama Local & OpenRouter Cloud)

---

## 1. Cấu hình Quản lý Phụ thuộc (`build.gradle`)

Dự án áp dụng Spring Boot version `3.2.5` kết hợp với **Spring AI Starter** (`1.0.0-M1`). Quản lý phiên bản tập trung bằng BOM (`spring-ai-bom`) để đảm bảo tính tương thích giữa các dependency.

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.5'
    id 'io.spring.dependency-management' version '1.1.4'
}

group = 'com.hoanganh.ai'
version = '0.0.1-SNAPSHOT'
description = 'session02-bai4-hybrid-ai'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
    // Khai báo repository Milestone để kéo các bản phát hành Spring AI
    maven { url '[https://repo.spring.io/milestone](https://repo.spring.io/milestone)' }
}

ext {
    set('springAiVersion', "1.0.0-M1")
}

dependencies {
    // Spring Boot Web Starter
    implementation 'org.springframework.boot:spring-boot-starter-web'

    // Spring AI Starter kết nối Ollama (Chạy mô hình mã nguồn mở ở môi trường Local)
    implementation 'org.springframework.ai:spring-ai-ollama-spring-boot-starter'

    // Spring AI Starter hỗ trợ chuẩn OpenAI (Dùng giao tiếp với OpenRouter API Cloud)
    implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter'

    // Testing
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}"
    }
}

tasks.named('test') {
    useJUnitPlatform()
}
2. Hệ thống File Cấu hình Properties
2.1. Cấu hình Profile Mặc định (src/main/resources/application.properties)
Cấu hình mặc định khi ứng dụng khởi chạy mà không truyền tham số profile từ ngoài vào:

Properties
# Kích hoạt profile mặc định là 'local' cho giai đoạn Development/Testing
spring.profiles.active=local
2.2. Cấu hình Môi trường Local (src/main/resources/application-local.properties)
Tích hợp mô hình chạy nội cục qua Ollama giúp tối ưu chi phí trong quá trình phát triển:

Properties
# Thông số kết nối Ollama Server local
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
2.3. Cấu hình Môi trường Cloud (src/main/resources/application-cloud.properties)
Tích hợp dịch vụ API Aggregator OpenRouter (tương thích giao thức OpenAI) sử dụng mô hình Gemini 2.5 Flash cho môi trường Staging/Production:

Properties
# Cấu hình OpenRouter Cloud API thông qua OpenAI Starter
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=[https://openrouter.ai/api/v1](https://openrouter.ai/api/v1)
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
3. Hướng dẫn Khởi chạy Ứng dụng ở Profile cloud qua CLI
Để chuyển đổi môi trường hoạt động sang Cloud Profile mà không can thiệp hay chỉnh sửa mã nguồn ứng dụng, thực hiện theo các phương án dưới đây:

Phương án 1: Sử dụng Gradle Wrapper (bootRun)
A. Trên Linux / macOS (Terminal Bash hoặc Zsh):
Bash
OPENROUTER_API_KEY="sk-or-v1-xxxxxx" ./gradlew bootRun --args='--spring.profiles.active=cloud'
B. Trên Windows (PowerShell):
PowerShell
$env:OPENROUTER_API_KEY="sk-or-v1-xxxxxx"
.\gradlew bootRun --args='--spring.profiles.active=cloud'
C. Trên Windows (Command Prompt - CMD):
DOS
set OPENROUTER_API_KEY=sk-or-v1-xxxxxx
gradlew bootRun --args="--spring.profiles.active=cloud"
Phương án 2: Đóng gói và Khởi chạy trực tiếp từ File JAR
Thực hiện đóng gói ứng dụng (bỏ qua bước test):

Bash
./gradlew build -x test
Khởi chạy ứng dụng qua lệnh java -jar với System Properties:

Bash
java -Dspring.profiles.active=cloud -DOPENROUTER_API_KEY="sk-or-v1-xxxxxx" -jar build/libs/session02-bai4-hybrid-ai-0.0.1-SNAPSHOT.jar
4. Nguyên tắc An toàn & Bảo mật Thông tin Cấu hình
Không ghi cứng Secret Key: Tuyệt đối không hardcode API Key (OPENROUTER_API_KEY) trực tiếp vào file .properties hoặc bất kỳ file mã nguồn nào đẩy lên hệ thống quản lý phiên bản (Git/GitHub).

Quản lý qua Environment Variable: Bắt buộc injection API Key thông qua biến môi trường (Environment Variables) của hệ điều hành hoặc thông qua Secret Manager của hệ thống Deployment (như Docker Secrets / Kubernetes ConfigMap/Secret) nhằm ngăn ngừa nguy cơ lộ lỗ hổng an ninh mạng.
```
