# một số tool performance test backend
## Một số cách thứ test
+ Performance Test: kiểm tra tốc độ của máy tính, tốc độ mạng hoặc thiết bị
+ Load Test: mô phỏng độ chịu tải thực tế của bất kỳ ứng dụng hoặc trang web. vd kiểm tra số lượng request của user cùng 1 lúc.
+ Stress Test: Kiểm tra xem hệ thống hoạt động như thế nào khi quá tải và cách hệ thống phục hồi khi xảy ra lỗi.

##### Apache benchmark
- Cài đặt trên Window: khi cài đặt xampp đã có sẵn Apache benchmark nên ta chỉ cần cài biết môi trường với đường dẫn mặc định là `C:\xampp\apache\bin`
- cmd tham số cơ bản: `ab -n <Số lượng request> -c <Số lượng đồng thời> <IP hoặc Domain>:<port><path>`
- Lênh ex: ` ab -n 10 -c 2 -g data.txt http://10.10.11.38/`

##### Autocannon 
+ cài đặt với npm: https://www.npmjs.com/package/autocannon

##### Loadtest 
+ cài đặt với npm: https://www.npmjs.com/package/loadtest