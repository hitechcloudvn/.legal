<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Pháp lý: Một nơi duy nhất cho giấy phép, thông báo và chính sách của các dự án HiTechCloud"></p>

# HiTechCloud Pháp lý

[English](README.md) · **Tiếng Việt**

Kho này là nguồn tài liệu pháp lý trung tâm cho website, sản phẩm và kho mã nguồn của HiTechCloud, do Công ty Cổ Phần Giải Pháp Công Nghệ và Phần Mềm Phổ Tuệ duy trì. Nhà phát triển dẫn liên kết tới tài liệu ở đây thay vì sao chép rồi sửa. Trang này chỉ để hướng dẫn: **nội dung của [LICENSE](LICENSE) và [NOTICE](NOTICE) mới có giá trị**.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/legal-vi.pptx), [PDF](docs/presentation/legal-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Trong kho có những gì: Giấy phép mặc định; Quyền thương mại; Thông báo pháp lý; Chính sách bảo mật; Quy tắc đóng góp; Toàn vẹn tệp"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Tìm tệp LICENSE → Có tệp riêng → Không có → Dùng thương mại"></p>

## Tìm tài liệu

| Câu hỏi | Tài liệu |
|---|---|
| Kho HiTechCloud không có tệp LICENSE thì tôi được làm gì? | [LICENSE](LICENSE), giải thích tại [docs/licensing-vi.md](docs/licensing-vi.md) |
| Tôi muốn dùng cho mục đích thương mại | [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) |
| Ai sở hữu nội dung, có nhắc tới nhãn hiệu nào? | [NOTICE](NOTICE), [docs/legal-vi.md](docs/legal-vi.md) |
| Tên doanh nghiệp, mã số thuế, địa chỉ, liên hệ | [README-LICENSE.md](README-LICENSE.md#thông-tin-doanh-nghiệp) |
| Báo lỗi bảo mật thế nào? | [SECURITY.md](SECURITY.md) |
| Đề xuất thay đổi thế nào? | [CONTRIBUTING.md](CONTRIBUTING.md), [docs/pull-requests.md](docs/pull-requests.md) |
| Kho này được bảo trì ra sao? | [docs/maintenance.md](docs/maintenance.md) |

## Quy tắc giấy phép mặc định

Kho mã nguồn của chủ thể có quyền nếu có tệp LICENSE riêng thì áp dụng tệp đó. Nếu không có, áp dụng [LICENSE](LICENSE) ở kho này. Quy tắc đầy đủ cùng ví dụ về việc được phép và việc bị hạn chế nằm ở [README-LICENSE.md](README-LICENSE.md#mô-hình-cấp-phép).

## Dành cho nhà phát triển

- Dẫn chiếu tài liệu từ kho này và dùng phiên bản ở nhánh `main`.
- Giữ nguyên tên tệp, địa chỉ và tiêu đề trừ khi được chấp thuận.
- Không sao chép rồi sửa tài liệu pháp lý trong kho ứng dụng.
- Không đổi câu chữ pháp lý khi chưa được đội pháp lý hoặc quản lý chấp thuận.

## Toàn vẹn tệp

`sha256-checksums.txt` ghi SHA-256 của mọi tệp. Workflow [verify-sha256](.github/workflows/verify-sha256.yml) so sánh danh sách này với kho ở mỗi pull request và cập nhật lại sau khi có push vào `main`. Tự kiểm tra bản sao của bạn:

```bash
sha256sum -c sha256-checksums.txt
```

## Bản quyền

Copyright (c) 2026 Công ty Cổ Phần Giải Pháp Công Nghệ và Phần Mềm Phổ Tuệ (bao gồm thương hiệu HiTechCloud). Mã nguồn công khai theo [LICENSE](LICENSE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Giấy phép thương mại](COMMERCIAL-LICENSE.md) · [Thông báo pháp lý](NOTICE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
