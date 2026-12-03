# Report figures

Technical figures from the [original report](../original/report.docx), in source order. Figures that share a source caption are separate panels.

| Image | Original report caption |
| --- | --- |
| [report-03.png](report-03.png) | Hình 1. 1 Quy ước ánh xạ vector 128 bit vào ma trận trạng thái AES |
| [architecture.png](architecture.png) | Hình 1. 2 Luồng xử lý của lõi mã hóa AES-128 |
| [report-05.png](report-05.png) | Hình 1. 3 Trình tự sinh một khóa vòng AES-128 |
| [report-06.png](report-06.png) | Hình 1. 4 Datapath vòng thường và vòng cuối |
| [report-07.png](report-07.png) | Hình 2. 1 Kết quả module sbox |
| [report-08.png](report-08.png) | Hình 2. 2 Kết quả module addroundkey |
| [report-09.png](report-09.png) | Hình 2. 3 Kết quả module shiftrows |
| [report-10.png](report-10.png) | Hình 2. 4 Kết quả module mixcolums |
| [report-11.png](report-11.png) | Hình 2. 5 Kết quả module subbytes |
| [report-12.png](report-12.png) | Hình 2. 6 Kết quả module key_expansion |
| [report-13.png](report-13.png) | Hình 2. 7 Kết quả module round |
| [report-14.png](report-14.png) | Hình 2. 8 Kết quả module controller |
| [report-15.png](report-15.png) | Hình 2. 9 Kết quả module aes_top |
| [report-16.png](report-16.png) | Hình 2. 10 Kết quả module aes_top_tv |
| [rtl-waveform.png](rtl-waveform.png) | Hình 2.11: Dạng sóng AES_top |
| [report-18.png](report-18.png) | Hình 3. 1 Danh sách các module RTL của AES-128 |
| [report-19.png](report-19.png) | Hình 3. 2 Bằng chứng kiểm tra cấu trúc, thống kê và GLS |
| [report-20.png](report-20.png) | Hình 3. 3 Danh sách số lượng các cell |
| [report-21.png](report-21.png) | Hình 3. 3 Danh sách số lượng các cell |
| [report-22.png](report-22.png) | Hình 4. 1 Analysis view và các ràng buộc timing chính |
| [report-23.png](report-23.png) | Hình 4. 2 Các ràng buộc timing |
| [report-24.png](report-24.png) | Hình 4. 2 Các ràng buộc timing |
| [report-25.png](report-25.png) | Hình 4. 3 Đường setup tới hạn ở VIEW_SETUP |
| [report-26.png](report-26.png) | Hình 4. 4 Đường hold giữa hai tầng reset synchronizer |
| [report-27.png](report-27.png) | Hình 4. 5 Trích các vi phạm transition và capacitance |
| [report-28.png](report-28.png) | Hình 4. 6 Kết quả kiểm tra reset và Pre-STA stage-gate. |
| [report-29.png](report-29.png) | Hình 5. 1 Flow stage-by-stage được sử dụng trong project. |
| [report-30.png](report-30.png) | Hình 5. 2 Kích thước floorplan và vùng core |
| [floorplan.png](floorplan.png) | Hình 5. 3 Floorplan trong Innovus sau stage 01. |
| [report-32.png](report-32.png) | Hình 5. 4 Power ring/stripes và thông số die/core sau stage 02. |
| [report-33.png](report-33.png) | Hình 5. 5 Chi tiết power grid trên các hàng standard cell. |
| [placement.png](placement.png) | Hình 5. 6 Toàn cảnh placement sau stage 04. |
| [report-35.png](report-35.png) | Hình 5. 7 Phóng to hàng cell và power rails sau placement. |
| [report-36.png](report-36.png) | Hình 5. 8 Pre-CTS timing summary. |
| [report-37.png](report-37.png) | Hình 5. 8 Pre-CTS timing summary. |
| [report-38.png](report-38.png) | Hình 5. 9 checkPlace và utilization ở pre-CTS. |
| [report-39.png](report-39.png) | Hình 5. 10 Clock DAG: 7 buffers được chèn. |
| [report-40.png](report-40.png) | Hình 5. 11 Skew group summary của AES_CLK. |
| [report-41.png](report-41.png) | Hình 5. 12 Min/max clock path và insertion delay. |
| [report-42.png](report-42.png) | Hình 5. 13 Setup CTS timing summary. |
| [report-43.png](report-43.png) | Hình 5. 13 Setup CTS timing summary. |
| [report-44.png](report-44.png) | Hình 5. 14 Hold CTS timing summary. |
| [report-45.png](report-45.png) | Hình 5. 14 Hold CTS timing summary. |
| [report-46.png](report-46.png) | Hình 5. 15 Setup Post-CTS timing summary. |
| [report-47.png](report-47.png) | Hình 5. 15 Setup Post-CTS timing summary. |
| [report-48.png](report-48.png) | Hình 5. 16 Hold Post-CTS timing summary. |
| [report-49.png](report-49.png) | Hình 5. 16 Hold Post-CTS timing summary. |
| [routed-layout.png](routed-layout.png) | Hình 5. 17 Toàn bộ signal routing và power grid ở layout cuối. |
| [report-51.png](report-51.png) | Hình 5. 18 Setup sau post-route optimization; DRV đã sạch. |
| [report-52.png](report-52.png) | Hình 5. 19 Hold sau post-route optimization. |
| [report-53.png](report-53.png) | Hình 5. 20 checkPlace sau filler: mật độ hình học 98.73%. |
| [report-54.png](report-54.png) | Hình 5. 21 Quá trình verify_drc. |
| [report-55.png](report-55.png) | Hình 5. 22 Connectivity verification hoàn tất, 0 violation. |
| [final-setup.png](final-setup.png) | Hình 5. 23 Final setup WNS +4.137 ns; TNS 0; DRV sạch. |
| [final-hold.png](final-hold.png) | Hình 5. 24 Final hold WNS +0.021 ns; TNS 0. |
| [final-connectivity.png](final-connectivity.png) | Hình 5. 25 Final connectivity sau timing/ECO. |
| [report-59.png](report-59.png) | Hình 5. 26 Kích thước các file xuất cuối flow. |
| [report-60.png](report-60.png) | Hình 6. 1 Diễn biến setup/hold WNS qua các mô hình phân tích khác nhau. |
| [report-61.png](report-61.png) | Hình 7. 1 Kết quả Post-Layout Simulation trên GTKWave. |
