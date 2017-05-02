## 1. Install Swagger Package
Nuget Console 열어서 아래의 코드 입력 후 엔터

    Install-Package Swashbuckle -Pre

## 2. Startup.cs 코드 추가

### 2.1 ConfigureServices Method에 추가

    services.AddSwaggerGen();

### 2.2 Configure Method에 아래 코드 추가

    app.UseSwagger();

    app.useSwaggerUi();

## 3. launchSettings.json 변경

    "launchUrl" : "swagger/ui"

