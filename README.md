## Tên: Lý Văn Kiên
## Mssv: K225480106101
## Lớp: 58KTPM

**Bài tập 05:**  
# - lý thuyết: 
   + docker là gì? 
  + các keyword được sử dụng trong docker-compose.yml
  để mô tả 1 service, network, volume,...
  liệt kê + ý nghĩa của từ khoá đó + ví dụ minh hoạ
  + ưu điểm khi triển app sử dụng docker là gì?
  + dùng docker: tạo app, test app OK trên laptop cá nhân
      giờ muốn triển khai app này trên máy chủ thật ko có internet
      thì các bước cần làm là?
  - thực hành áp dụng: APP MONITOR + ALERT DATA REALTIME
    sử dụng docker compose có nhiều serivce 
    và các thành phần cần thiết để tạo thành ứng dụng:
     + nodered liên tục lấy dữ liệu từ nguồn nào đó (chứng khoán, thời tiết, giá vàng,...)
       nguồn thực tế, số liệu luôn động sau thời gian ngắn
     + nodered lưu trữ dữ liệu vào 2 database: mariadb để lưu giá trị tức thời
       lưu lịch sử vào influxdb
     + sử dụng grafana để trực quan hoá dữ liệu: vẽ biểu đồ
     + sử dụng nginx để làm webserver
       chạy 1 trang web html+js+css làm front-end
       js: lấy dữ liệu tức thời trong mariadb qua (ajax | socket) 
           gọi api (api tự build bằng Flask giống bt1)
           api trả về giá trị tức thời trong mariadb
           hiển thị lên web, auto hiển thị số mới khi thay đổi
       sử dụng iframe để gọi grafana
       hiển thị biểu đồ dữ liệu lịch sử của thông số đã lưu
     + QUAN SÁT DỮ LIỆU LỊCH SỬ => GIÁ TRỊ BẤT THƯỜNG
       (VD MIỀN A..B: OK, DƯỚI A: ALERT LOW, TRÊN B: ALERT HIGH)
     + nodered: kết hợp bot Telegram
       khi dữ liệu not OK, thì gửi tin nhắn từ bot => group trên telegram
       group đã add bot vào: (nhóm đã có 2 người), add thêm 1875746636 thành 3 người
       mỗi khi bot gửi dữ liệu vào nhóm: mọi member of group đều nhận đc
       nội dung alert: tường minh, có value gây alert

     xuất tất cả các container ra file nén.
     xoá mọi container đang chạy
     load lại các container  từ file nén để khôi phục các container đã xoá 
------------------------------------------------------------------------------------------------------------------------------------------
# Bài Làm: 
I. Lý thuyết
   1. docker là gì?
     + Docker là một nền tảng mã nguồn mở cho phép các lập trình viên đóng gói, vận chuyển và chạy các ứng dụng bên trong các môi trường cô lập gọi là Container.
     + Thay vì ảo hóa toàn bộ phần cứng (như Ảo hóa truyền thống - Virtual Machine), Docker sử dụng chung nhân hệ điều hành (Kernel) của máy host, giúp ứng dụng chạy nhẹ hơn, khởi động nhanh hơn và tốn ít tài nguyên hơn.
--------------------------------------------------------------------------------------------------------------------------------------------  
2. Các keyword trong docker-compose.yml.
   - File docker-compose.yml cấu trúc hóa việc quản lý đa container. Dưới đây là các từ khóa cốt lõi phân theo thành phần:
A. Cấp độ gốc (Root Level)
      + version: Định nghĩa phiên bản cấu trúc của file docker-compose (Ví dụ: '3.8').
      + services: Định nghĩa danh sách các container sẽ được khởi tạo.
      + networks: Định nghĩa các mạng ảo để các container giao tiếp với nhau.
      + volumes: Định nghĩa các vùng lưu trữ dữ liệu bền vững độc lập với vòng đời container.
B. Trong một Service (Container)
   - image:
     + Ý nghĩa: Chỉ định Image được dùng để build container.
     + Ví dụ minh họa: image: mariadb:10.6
   - container_name:
     + Ý nghĩa: Đặt tên cố định cho container (thay vì Docker tự sinh tên ngẫu nhiên).
     +  Ví dụ minh họa: container_name: my_grafana
   - ports:
     + Ý nghĩa: Mapping cổng từ Máy host sang Container (Host_Port:Container_Port).
     + Ví dụ minh họa: ports: - "8080:80"
   - environment:
     + Ý nghĩa: Khai báo các biến môi trường (Cấu hình bên trong ứng dụng).
     + Ví dụ minh họa: environment:
                     - MYSQL_ROOT_PASSWORD=123
   - volumes:
     + Ý nghĩa: Gắn một Volume hoặc thư mục từ máy Host vào bên trong Container.
     + Ví dụ minh họa:    volumes:
                        - db_data:/var/lib/mysql
   - networks:
     +  Ý nghĩa: Chỉ định container này tham gia vào mạng ảo nào.
     +  Ví dụ minh họa:   networks:
                        - monitor-net
   - depends_on:
     + Ý nghĩa: Thiết lập thứ tự khởi động (Container này phải chạy trước container kia).
     + Ví dụ minh họa: depends_on:
                     - mariadb
   - restart:
     + Ý nghĩa: Chính sách tự động khởi động lại container khi bị lỗi hoặc máy host reboot.
     + Ví dụ minh họa: restart: always
------------------------------------------------------------------------------------------------------------------------------------------------
3. Ưu điểm khi triển khai ứng dụng bằng Docker
   - Nhất quán môi trường (Idempotency): Giải quyết triệt để câu nói "Code chạy tốt trên máy em nhưng lỗi trên server". Chạy ở đâu cũng như nhau.
   - Tối ưu tài nguyên: Container chia sẻ kernel của OS host nên nhẹ hơn VM (Virtual Machine) rất nhiều.
   - Khởi động siêu tốc: Tính bằng mili-giây hoặc giây, thay vì mất vài phút như máy ảo.
   - Dễ bảo trì và mở rộng: Kiến trúc Microservices cực kỳ phù hợp với Docker; hỏng service nào chỉ cần restart hoặc replace đúng service đó.
--------------------------------------------------------------------------------------------------------------------------------------------------
4. Triển khai Offline (Môi trường Air-Gapped / Không có Internet)
   - Khi đã chạy OK ở localhost, muốn mang sang máy chủ không có mạng, bạn thực hiện quy trình sau:
     + Bước 1 (Tại máy cá nhân - Có mạng): Tải tất cả các image cần thiết về. Dùng lệnh docker save để đóng gói các image thành file .tar.( docker save -o my_images.tar node-red:latest mariadb:latest influxdb:latest grafana/grafana:latest nginx:alpine flask_api_image:latest).
     + Bước 2 (Chuyển file): Dùng USB, ổ cứng di động hoặc mạng nội bộ (LAN) để copy file my_images.tar và toàn bộ thư mục code (chứa docker-compose.yml, mã nguồn Flask, Frontend, cấu hình Nginx...) sang máy chủ thật.
     + Bước 3 (Tại máy chủ thật - Không mạng): Load ngược file .tar thành các Image nội bộ của Docker:( docker load -i my_images.tar).
     + Bước 4: Chạy lệnh docker compose up -d để khởi chạy toàn bộ hệ thống từ các image vừa load.
---------------------------------------------------------------------------------------------------------------------------------------------------
II. thực hành áp dụng: APP MONITOR + ALERT DATA REALTIME
1. sử dụng docker compose có nhiều serivce 
    và các thành phần cần thiết để tạo thành ứng dụng:
     + nodered liên tục lấy dữ liệu từ nguồn nào đó (chứng khoán, thời tiết, giá vàng,...)
       nguồn thực tế, số liệu luôn động sau thời gian ngắn
     + nodered lưu trữ dữ liệu vào 2 database: mariadb để lưu giá trị tức thời
       lưu lịch sử vào influxdb
     + sử dụng grafana để trực quan hoá dữ liệu: vẽ biểu đồ
     + sử dụng nginx để làm webserver
       chạy 1 trang web html+js+css làm front-end
       js: lấy dữ liệu tức thời trong mariadb qua (ajax | socket) 
           gọi api (api tự build bằng Flask giống bt1)
           api trả về giá trị tức thời trong mariadb
           hiển thị lên web, auto hiển thị số mới khi thay đổi
       sử dụng iframe để gọi grafana
       hiển thị biểu đồ dữ liệu lịch sử của thông số đã lưu
     + QUAN SÁT DỮ LIỆU LỊCH SỬ => GIÁ TRỊ BẤT THƯỜNG
       (VD MIỀN A..B: OK, DƯỚI A: ALERT LOW, TRÊN B: ALERT HIGH)
     + nodered: kết hợp bot Telegram
       khi dữ liệu not OK, thì gửi tin nhắn từ bot => group trên telegram
       group đã add bot vào: (nhóm đã có 2 người), add thêm 1875746636 thành 3 người
       mỗi khi bot gửi dữ liệu vào nhóm: mọi member of group đều nhận đc
       nội dung alert: tường minh, có value gây alert
----------------------------------------------------------------------------------------------------------------------------------------------------
- setup file dockeryml
<img width="1194" height="752" alt="image" src="https://github.com/user-attachments/assets/2646811e-66e0-4692-b59b-5245062ffae1" />
----------------------------------------------------------------------------------------------------------------------------------------------------
- set up file flask api.txt
<img width="689" height="766" alt="image" src="https://github.com/user-attachments/assets/73abb8e5-5e71-4287-a1ce-f4a2f13a45c4" />
----------------------------------------------------------------------------------------------------------------------------------------------------
- set up file flask_api/app.py
<img width="1142" height="756" alt="image" src="https://github.com/user-attachments/assets/3b01a31e-7cd2-49ea-871d-d825e795ecb8" />
----------------------------------------------------------------------------------------------------------------------------------------------------
- set up file flask_api/Dockerfile
<img width="883" height="756" alt="image" src="https://github.com/user-attachments/assets/07523c44-9a91-45bf-8ddb-3b3dc2929a69" />
-----------------------------------------------------------------------------------------------------------------------------------------------------
- thiết lập giao diện html tại file frontend
<img width="1484" height="776" alt="image" src="https://github.com/user-attachments/assets/ca718051-3d06-4f03-ba6a-3c0d87623748" />
-----------------------------------------------------------------------------------------------------------------------------------------------------
- đã pull các service và khởi chạy
<img width="1496" height="637" alt="image" src="https://github.com/user-attachments/assets/43260343-b1fd-4355-9254-89b929406f9b" />
-----------------------------------------------------------------------------------------------------------------------------------------------------
- truy cập nodered, import các note
- các note đã tự động được thêm
<img width="1232" height="450" alt="image" src="https://github.com/user-attachments/assets/89fe01e6-eeb7-41b0-98ac-b12c88bc1319" />
-----------------------------------------------------------------------------------------------------------------------------------------------------
- set up add token telegram và add nhóm tại node telegram trên node red
<img width="1457" height="862" alt="image" src="https://github.com/user-attachments/assets/5db42aa3-2f54-42ef-b488-f4930b009279" /><img width="1359" height="779" alt="image" src="https://github.com/user-attachments/assets/f295a294-c53d-4e3c-a331-f29870056570" /><img width="913" height="695" alt="image" src="https://github.com/user-attachments/assets/dc9f53ac-99ee-475f-bb1e-286896dedb56" />
-----------------------------------------------------------------------------------------------------------------------------------------------------
- set up grafana để trực quan hoá dữ liệu: vẽ biểu đồ
  <img width="1913" height="971" alt="image" src="https://github.com/user-attachments/assets/c13c460b-de8a-461f-ab30-82b627adbfb8" /><img width="1866" height="913" alt="image" src="https://github.com/user-attachments/assets/fd3108d2-fda2-496d-a2c4-b80ed7df425b" />

- set up lại các note
  <img width="1014" height="580" alt="image" src="https://github.com/user-attachments/assets/ac0562f8-08e6-47a4-9388-a1e042f10f98" />
<img width="1102" height="612" alt="image" src="https://github.com/user-attachments/assets/fc980eab-90cd-46cb-b0bc-68b0ffa9ac93" />
-----------------------------------------------------------------------------------------------------------------------------------------------------

- set up ngưỡng cảnh báo bằng tin nhắn vào nhóm:
<img width="1195" height="872" alt="image" src="https://github.com/user-attachments/assets/e3982e07-7472-4604-8532-220c053bcbe1" /><img width="1183" height="756" alt="image" src="https://github.com/user-attachments/assets/e4d95d18-b381-4e05-9cf9-2e2feceae7e7" />
-----------------------------------------------------------------------------------------------------------------------------------------------------****
- kết quả giao diện frontend và cảnh báo tin nhắn về nhóm:
  <img width="1435" height="981" alt="image" src="https://github.com/user-attachments/assets/52c91489-0ad8-4d42-a4ea-006223edd6ea" /><img width="1804" height="925" alt="image" src="https://github.com/user-attachments/assets/a9422763-53f1-4d79-b32f-fcd589284d35" />
  <img width="1429" height="771" alt="image" src="https://github.com/user-attachments/assets/e3f55997-f602-4b73-80f7-a5b6d65db5e0" />
-----------------------------------------------------------------------------------------------------------------------------------------------------****
- xoá mọi container đang chạy
- load lại các container  từ file nén để khôi phục các container đã xoá
  <img width="570" height="233" alt="image" src="https://github.com/user-attachments/assets/c7af2e78-6b49-48f9-927b-4b9aef77f376" /><img width="1613" height="368" alt="image" src="https://github.com/user-attachments/assets/75f5c462-48a0-4177-b6a8-6be0a2664b22" />








