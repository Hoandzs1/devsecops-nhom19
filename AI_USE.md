\# Khai báo sử dụng AI (AI\_USE.md)



\## 1. Công cụ AI đã sử dụng

\- \*\*Gemini / ChatGPT:\*\* Hỗ trợ gợi ý cấu trúc tài liệu `README.md`, tối ưu hóa cú pháp cấu hình GitHub Actions (`.github/workflows/devsecops.yml`), Kubernetes manifests (`k8s/`), và giải thích các lỗi kiểm thử bảo mật (Gitleaks, Semgrep, Trivy, OWASP ZAP).



\## 2. Phạm vi sử dụng

\- Toàn bộ kiến trúc hệ thống, mã nguồn ứng dụng Flask (`app/`), kịch bản kiểm thử đơn vị (`tests/test\_app.py`) và các luật kiểm tra bảo mật tùy chỉnh đều được nhóm tự thiết kế, triển khai và làm chủ.

\- Công cụ AI chỉ đóng vai trò tham khảo cú pháp cấu hình, rà soát lỗi biên dịch và chuẩn hóa trình bày báo cáo.



\## 3. Quy trình kiểm thử và xác minh kết quả

Mọi đoạn cấu hình hoặc gợi ý từ AI đều được nhóm kiểm chứng thực tế qua các bước:

1\. Chạy kiểm thử đơn vị cục bộ bằng lệnh `python -m pytest -q` (đảm bảo 100% test case đều passed).

2\. Kiểm tra vận hành container thực tế qua Docker và `docker-compose`.

3\. Chạy tự động toàn bộ quy trình DevSecOps trên GitHub Actions (Gitleaks, Semgrep, Trivy, OWASP ZAP) và xác nhận trạng thái tích xanh trước khi gộp code vào nhánh `main`.



\## 4. Cam kết của nhóm

\- Nhóm 19 (Nguyễn Tiến Trường, Mai Thư Hoàn, Hoàng Văn Phương) cam kết chịu trách nhiệm hoàn toàn về tính chính xác, bảo mật và chất lượng của toàn bộ mã nguồn cũng như tài liệu nộp trong kho lưu trữ này.

