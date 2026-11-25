# Build và cấu hình phục vụ ứng dụng

[Mục lục kiến trúc](README.md)

<!-- Tách cấu hình source, artifact build và container đang chạy vì có file triển khai không chứng minh môi trường production đang dùng đúng cấu hình đó. -->

## 1. Script và cấu hình biên dịch

| Thành phần | Giá trị trong checkout | Căn cứ |
|---|---|---|
| Start | PORT=4200 react-scripts start. | [package.json](../../../package.json) |
| Start Windows | set PORT=4200 & react-scripts start. | [package.json](../../../package.json) |
| Build | GENERATE_SOURCEMAP=false react-scripts build. | [package.json](../../../package.json) |
| Test | react-scripts test. | [package.json](../../../package.json) |
| TypeScript | target es5, module esnext, jsx react-jsx, noEmit=true. | [tsconfig.json](../../../tsconfig.json) |
| Kiểm tra kiểu | strict=false, allowJs=true, skipLibCheck=true; include src. | [tsconfig.json](../../../tsconfig.json) |
| ESLint | extends react-app và react-app/jest trong manifest. | [package.json](../../../package.json) |
| Dependency | Có package-lock.json; Dockerfile dùng npm install. | [lockfile](../../../package-lock.json), [Dockerfile](../../../Dockerfile) |

Đây là cấu hình khai báo, chưa có kết quả build/test từ lượt lập tài liệu này. Việc import trực tiếp các module không đủ để xác định kích thước bundle/chunk nếu chưa phân tích artifact.

## 2. Docker hai stage

| Stage | Các bước chính trong Dockerfile |
|---|---|
| builder | node:20-alpine → WORKDIR /app → copy package*.json → npm install → copy source → đặt các biến URL dạng placeholder → npm run build. |
| runtime | nginx:alpine → cài gettext → bỏ config mặc định → copy nginx.conf → copy build vào /usr/share/nginx/html → copy entrypoint → EXPOSE 80. |
| Khởi động | ENTRYPOINT /docker-entrypoint.sh; CMD nginx -g daemon off;. |

Căn cứ: [Dockerfile](../../../Dockerfile), [.dockerignore](../../../.dockerignore). .dockerignore hiện loại node_modules, build, dist và .git. Tài liệu không liệt kê giá trị hoặc nội dung .env.

## 3. Build-time và thay placeholder lúc start

Source đọc process.env.REACT_APP_* trong config; Dockerfile đặt một số giá trị dưới dạng literal `${REACT_APP_...}` trước build. Entrypoint dùng envsubst với allowlist trên mọi file .js dưới thư mục phục vụ, ghi qua file tạm rồi thay file và exec lệnh container.

| Biến | Export tại src/config.ts | Placeholder Docker và allowlist entrypoint |
|---|---|---|
| REACT_APP_BASE_URL | baseURL. | Có. |
| REACT_APP_API_TRA_CUU | apiTraCuu. | Có. |
| REACT_APP_API_CAPTCHA | apiCaptcha. | Có. |
| REACT_APP_API_CRAWL_URL | baseApiCrawlURL. | Có. |
| REACT_APP_API_CQT | Không có export tại config.ts đã đọc. | Có. |
| REACT_APP_ENABLE_MTAX_V2 | enableMtaxV2, so sánh với chuỗi false. | Không nằm trong ENV placeholder/allowlist entrypoint hiện tại. |

Căn cứ: [config.ts](../../../src/config.ts), [Dockerfile](../../../Dockerfile), [entrypoint](../../../docker-entrypoint.sh).

Vì allowlist không có REACT_APP_ENABLE_MTAX_V2, không mô tả cờ này là được thay runtime bởi entrypoint hiện tại. Giá trị trong bundle cụ thể còn phụ thuộc môi trường lúc build; chưa đọc bundle đã phát hành để xác nhận. Entrypoint chỉ cảnh báo biến rỗng rồi tiếp tục, không có exit riêng cho từng biến rỗng trong vòng kiểm tra.

Không mô tả cơ chế này thành một file cấu hình JSON được fetch runtime: source/entrypoint đang thể hiện thay nội dung JS đã build. Việc đổi environment của một container/image đang vận hành có tác động thế nào cần kiểm tra đúng quy trình tạo/start container và artifact thực tế.

## 4. Nginx phục vụ SPA

| Cấu hình | Hành vi khai báo |
|---|---|
| listen/root/index | Cổng 80, thư mục /usr/share/nginx/html, index.html. |
| location / | try_files URI/file/thư mục, fallback /index.html. |
| location /static/ | expires 1y và Cache-Control public, immutable. |
| Regex tài nguyên | Các đuôi js/css/ảnh/font được cache 1 năm và immutable; regex không kiểm tra bắt buộc tên file có hash dù comment nói tài nguyên hash. |
| gzip | Bật gzip và danh sách MIME trong file cấu hình. |

Căn cứ: [nginx.conf](../../../nginx.conf). File này không có location proxy_pass cho API; chỉ mô tả server static trong checkout, không kết luận toàn bộ hạ tầng không có reverse proxy khác.

## 5. Cấu hình CI trong repository

[.gitlab-ci.yml](../../../.gitlab-ci.yml) include template `/templates/docker-deploy.yml` từ project `msmi/ci-templates`, ref main; khai báo tên app cùng đường dẫn deploy UAT/PRD. Nội dung template được include không nằm trong phần source frontend đã đọc.

Vì chưa đọc template hoặc pipeline đang chạy, tài liệu không xác nhận thứ tự job, nhánh deploy, trạng thái pipeline hay image đang phục vụ. Các host/user và giá trị môi trường không được sao chép vào tài liệu này khi không cần để giải thích kiến trúc FE.

## 6. Mức bằng chứng triển khai

| Bằng chứng hiện có | Điều xác nhận được | Chưa xác nhận trong lượt này |
|---|---|---|
| package.json/tsconfig. | Cách script và compiler được khai báo. | Build hiện tại có pass hay không. |
| Dockerfile/entrypoint. | Các bước image và thay placeholder được viết trong checkout. | Image build được, JS thay đúng và không còn placeholder trên server. |
| nginx.conf. | Location/cache/gzip của file cấu hình. | Cấu hình Nginx/proxy thực tế đang chạy. |
| .gitlab-ci.yml. | Template và biến được repository tham chiếu. | Job thực thi, deployment thành công và phiên bản production. |
