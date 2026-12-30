# Bài 5. Chọn Pull hay Push cho 1.000 microservice?

Đề xuất dùng Prometheus Pull cho các dịch vụ chạy liên tục, kết hợp Service Discovery để tìm các bản sao đang hoạt động. Với tác vụ kết thúc trước lần thu thập kế tiếp, có thể đẩy kết quả vào Pushgateway rồi để Prometheus đọc lại.

## So sánh theo tình huống vận hành

| Tiêu chí | Pull | Push |
|---|---|---|
| Bên quyết định thời điểm | Prometheus lập lịch gọi HTTP tới từng endpoint. | Ứng dụng hoặc agent chủ động gửi theo lô hoặc theo sự kiện. |
| Khi máy thu ngừng hoạt động | Backend vẫn cập nhật bộ đếm cục bộ. Không phải chờ kết nối hay tích lũy hàng đợi gửi. Mất các mẫu trong khoảng gián đoạn. | Nếu gửi đồng bộ, timeout có thể làm chậm nghiệp vụ. Agent bất đồng bộ giảm ảnh hưởng nhưng cần giới hạn bộ đệm, retry và chính sách bỏ mẫu. |
| Chi phí phía ứng dụng | Mỗi lần scrape vẫn tốn CPU để kết xuất và truyền dữ liệu. | Có thể gom lô, nén và chuyển việc gửi sang agent. Nhiều agent retry cùng lúc có thể khiến máy thu quá tải khi phục hồi. |
| Nhận biết lỗi | `up=0` khi vẫn có target nhưng scrape thất bại. | Không có mẫu mới có thể do ứng dụng chết, mạng lỗi hoặc đơn giản là không có sự kiện. Cần heartbeat hoặc kiểm tra độ mới. |
| Kết nối mạng | Máy thu cần truy cập được endpoint nội bộ. | Thuận lợi khi máy gửi nằm sau NAT và chỉ được phép kết nối ra ngoài. |
| Vòng đời | Phù hợp với API sống lâu và có địa chỉ truy cập được. | Phù hợp với kết quả tác vụ tồn tại ngắn. Phải xử lý dữ liệu cũ ở nơi nhận. |

Agent của Datadog, Telegraf hoặc CloudWatch có thể đọc số liệu cục bộ rồi đẩy sang hệ thống tập trung. Một kiến trúc có thể dùng cả hai chiều ở các chặng khác nhau.

## Khi số lượng replica thay đổi

1. Trên Kubernetes, cấu hình `kubernetes_sd_configs` với vai trò `endpointslice` và quyền đọc, liệt kê, theo dõi tài nguyên cần thiết. Với hạ tầng khác có thể dùng registry Consul hoặc Eureka.
2. Prometheus theo dõi thay đổi từ API. Dùng `relabel_configs` để giữ đúng namespace, endpoint sẵn sàng và cổng metrics. Gán nhãn service và instance để phân biệt các bản sao. Scrape trực tiếp từng địa chỉ giúp tránh việc mỗi lần gọi qua bộ cân bằng tải lại gặp một replica khác.
3. Khi tăng số bản sao, target mới tự tham gia lịch scrape. Khi giảm, target bị loại và chuỗi dữ liệu cũ trở nên stale. Nếu toàn bộ replica biến mất, `up == 0` có thể không trả dòng nào. Cần đối chiếu số replica mong muốn với thực tế hoặc dùng `absent(up{job="checkout"})` nếu job luôn cần tồn tại.

Giả sử 1.000 target, mỗi target trả 500 mẫu mỗi 15 giây. Trung bình cần khoảng 67 yêu cầu HTTP và 33.333 mẫu mỗi giây. Nếu mỗi service có ba replica, cả hai con số tăng gấp ba. Cần đo thời gian scrape, số mẫu, dung lượng lưu trữ và số chuỗi trước khi chia target cho nhiều Prometheus. Tránh nhãn có vô số giá trị như mã đơn hàng. Có thể tăng chu kỳ cho metric ít biến động để giảm tải.

## CronJob chạy trong hai giây

Nếu hai lần scrape cách nhau 15 giây, job có thể khởi động và kết thúc giữa hai lần đó. Với một tác vụ tổng hợp toàn dịch vụ, job gửi kết quả cuối và thời điểm thành công gần nhất tới Pushgateway trước khi thoát. Prometheus tiếp tục pull từ gateway. Với cron gắn với một máy cụ thể, có thể ghi file cho textfile collector của Node Exporter.

Pushgateway giữ giá trị cũ cho đến khi bị thay thế hoặc xóa. Dùng khóa ổn định theo tên job, tránh tạo khóa theo từng lần chạy. Kiểm tra `time() - batch_last_success_timestamp_seconds` theo chu kỳ mong đợi, đồng thời kiểm tra trường hợp thiếu hẳn metric. `up` của gateway chỉ cho biết có thể đọc gateway. Không xóa ngay khi job kết thúc vì Prometheus có thể chưa kịp đọc.

## Thực nghiệm trong thư mục ex05

```bash
docker compose up -d
curl -fsS --retry 10 --retry-connrefused http://localhost:9091/-/ready
echo 'batch_rows 42' | curl -fsS --data-binary @- localhost:9091/metrics/job/nightly
sleep 10
curl -fsSG localhost:9090/api/v1/query --data-urlencode 'query=batch_rows{job="nightly"}'
curl -fsS -X DELETE localhost:9091/metrics/job/nightly
sleep 10
curl -fsSG localhost:9090/api/v1/query --data-urlencode 'query=absent(batch_rows{job="nightly"})'
docker compose down
```

Lệnh gửi đã thoát khi Prometheus đọc được 42 dòng. `honor_labels: true` giữ nhãn `job="nightly"`. Sau khi xóa nhóm và chờ lần scrape tiếp theo, `absent` trả 1. Thử nghiệm này minh họa vòng đời dữ liệu của batch job. Phần đánh giá 1.000 target là phép tính dung lượng dự kiến.

Kết quả chạy trong lab Ubuntu 24.04 với Docker-in-Docker nằm ở [run-output.txt](run-output.txt).

![Kết quả kiểm thử](pushgateway.png)
