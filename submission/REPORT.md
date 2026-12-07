# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Kiều Đình Văn · MSSV: `2A202603376` · Mã học viên: `2A202603376`

Máy đo: CPU, RAM, hệ điều hành:Intel Core i5-11400H có 6 lõi 12 luồng, 16GB, windows 11 · Compose: compose.yaml
## Phần A: ngân sách SLO

### A1. Ngân sách 100 ms

| Bước | Ước lượng p99 (ms) | Lý do |
|---|---:|---|
| Mạng vào/ra và hàng đợi | 15 | Mạng nội bộ cùng vùng; giới hạn queue và không tính thời gian client ngoài ngân hàng. |
| Xác thực, tra hồ sơ và quy tắc | 15 | Token đã được kiểm tra tại gateway; hồ sơ/quy tắc đọc từ cache hoặc DB gần ứng dụng. |
| Tính feature và gọi mô hình | 30 | Feature tính tại service và mô hình đã nạp sẵn trong bộ nhớ, không gọi dịch vụ ngoài. |
| Tra vector | ≤25 | SLO thành phần của đề bài |
| Ghi log và trả quyết định | 15 | Ghi log bất đồng bộ bền vững và trả phản hồi qua cùng mạng nội bộ. |

Tổng phân bổ đúng 100 ms nhưng không chừa headroom, và cộng p99 từng bước không đảm bảo p99 end-to-end ≤100 ms (đuôi có thể đồng biến, còn xác suất vượt hạn cộng dồn). Tôi đặt mục tiêu nội bộ 90 ms để giữ 10 ms headroom; với các giả định còn lại không đổi, cần nhắm p99 tra vector ≤15 ms, rồi đo trực tiếp p99 toàn luồng. Đây là mục tiêu thiết kế cần benchmark, không phải kết quả lab.

### A2–A3. Exact search và tải đồng thời

PaySim exact (`fraud.csv`, `index=none`): recall@10 1.0, p50 12.425 ms, p99 18.859 ms. Với 70,119 hàng đang lưu, phép đo exact nằm dưới 25 ms. Ước lượng thô tuyến tính: p99 18.859×(100,000,000/70,119) ≈ **26,900 ms (26.9 s)** ở 100 triệu hàng nếu chi phí khoảng cách quét tăng theo số vector và phần cứng/độ phân phối giữ nguyên. Đây không phải dự báo hiệu năng chính xác, nhưng cho thấy quét exact toàn bộ không thể đáp ứng 25 ms ở quy mô đó; cần ANN/phân vùng và benchmark theo cardinality thật. Không suy ra điểm gãy chính xác chỉ từ một kích thước.

`ramp.csv`, pg-hnsw `ef_search=40`: hai dòng đầu conc=1 và 2 có QPS=0 cùng 1/2 lỗi do client không kết nối được IPv6/endpoint; không dùng chúng để suy throughput. Ở các dòng hợp lệ, QPS tăng đến 1,987.4 ở conc=8 (p99 9.89 ms), sau đó giảm còn 1,717.5 ở conc=16 (p99 26.27 ms); đây là vùng đầu gối quan sát được. Theo định luật Little, L=X×R lần lượt 1, 2, 4, 8.01, 16.01, 32.05, 64.33, gần conc 1, 2, 4, 8, 16, 32, 64. Tại 16 client p99 đã vượt 25 ms, dù QPS cao.

Để ước tính 2,000 TPS, tôi lấy 1,488.7 QPS tại conc=4 làm mức tham chiếu mỗi replica (trước đầu gối, p99 6.00 ms), rồi chỉ lập kế hoạch 70% mức đó, khoảng 1,042 QPS/replica để chừa headroom. `ceil(2000/1042)=2`; cộng một replica dự phòng N+1 cho tổng **3 replica**. Đây là ước tính tuyến tính từ ramp một máy, cần xác nhận bằng thử nghiệm phân tán và giới hạn tài nguyên thực tế (`results/ramp.csv`).

## Phần B: index và đánh đổi

### B1. Recall–QPS trên Cohere 100K

| Engine | Cấu hình | Build (s) | Index (MB) | RAM (MB) | Set thấp nhất recall≥0.90 | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 71.4 | 371.1 | 888.7 | `ef_search=20` | 0.9035 | 2,825.2 |
| pg-halfvec | mặc định | 66.4 | 185.6 | 1,020.0 | `ef_search=20` | 0.9073 | 2,993.5 |
| pg-vchordrq | mặc định | 11.7 | 394.4 | 905.3 | `probes=20` | 0.9495 | 1,432.0 |
| qd-int8 | mặc định | 17.3 | 402.0 | 508.4 | `ef=32` | 0.9086 | 1,851.8 |

Nguồn: `results/sweep.csv`; các số cấu hình được chọn từ những dòng đạt recall≥0.90. Hình Pareto: `results/pareto.png`. VectorChord build 11.7 s so với HNSW 71.4 s, nhanh hơn **khoảng 6.1 lần** ở phép đo này; tại điểm thấp nhất vượt 0.90, QPS là 1,432.0 so với HNSW 2,825.2. `halfvec` giảm index từ 371.1 xuống 185.6 MB (~50%), trong khi lượt đo này cho QPS 2,993.5 so với 2,825.2 ở cùng recall xấp xỉ. Vector nhỏ hơn giảm đọc bộ nhớ/băng thông; cột RAM là `mem_mb` của container theo `docker stats` (gồm page cache và `shared_buffers=1GB`), nên không phản ánh riêng kích thước index (1,020.0 so với 888.7 MB).

### B2. Độ dao động

Ba lần `qd-int8`, `ef=64`: QPS 1,360.6 / 1,388.9 / 1,719.9; recall cả ba lần 0.9509 (`sweep.csv`, ba dòng 16:09:54–16:10:28). QPS dao động trong khoảng 359.3 (trung bình 1,489.8; khoảng 24.1% trung bình). Với chỉ ba lần đo, khác biệt nhỏ hơn khoảng dao động này chưa đủ căn cứ kết luận cấu hình nhanh hơn; cần thêm lần lặp/kiểm soát tải máy.

### B3. PaySim: retrieval và chỉ số gian lận

| Index/cấu hình | Recall@10 | Fill | Catch@1% FPR | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Exact (`none`) | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 18.859 |
| HNSW `ef_search=5` | 0.4784 | 0.5006 | 0.8683 | 0.9623 | 1.132 |
| HNSW `ef_search=10` | 0.9475 | 1.0000 | 0.8694 | 0.9754 | 1.650 |
| HNSW `m=4`, `ef_search=10` | 0.6851 | 1.0000 | 0.8615 | 0.9725 | 1.298 |
| IVFFlat `lists=265`, `probes=1` | 0.8768 | 0.9994 | 0.8939 | 0.9777 | 2.327 |

Nguồn: `results/fraud.csv`. **B3a – Fill <1:** với `ef_search=5`, HNSW chỉ duyệt/trả tối đa xấp xỉ 5 ứng viên trước khi điều kiện top-10 kết thúc; do đó fill trung bình 0.5006 (5.006/10) là hệ quả của ngân sách ứng viên nhỏ hơn k, không phải lỗi SQL. Nếu production tính điểm trung bình trên hàng trả về, mẫu số và độ tin cậy thay đổi âm thầm. Metric sản xuất cụ thể cần theo dõi là tỷ lệ truy vấn trả đủ 10 hàng (`fill=1`), cùng `catch@1% FPR` trên nhãn đã xác nhận; đặt cảnh báo khi tỷ lệ đủ-k giảm hoặc catch dưới ngưỡng đã thống nhất.

**B3b – hai build và hai giá trị m:** ở `m=16`, hai build độc lập cho `ef_search=10` có recall 0.9475/0.9683, catch 0.8694/0.8800; ở `m=4`, cùng `ef=10` có recall 0.8625/0.6851, catch 0.8811/0.8615 (`results/fraud.csv`, timestamp 16:11 và 16:14). Chênh recall giữa hai build `m=4` là 0.1774 và catch chênh 0.0196, lớn hơn nhiều biến động `m=16`; graph thưa hơn (m nhỏ) có thể giảm kết nối/khả năng tìm láng giềng, còn seed và thứ tự insert làm graph cụ thể khác nhau. Với `m=16`, khi tăng `ef=5→10`, recall tăng 0.4691/0.4813 nhưng catch chỉ đổi +0.0011/−0.0020; ở `ef=5`, fill chỉ 0.5006/0.5004 nên catch còn lẫn tác động trả thiếu hàng (xấp xỉ 5/10). Cần đặt SLO cho cả recall và catch@1% FPR, đo đủ-k và lặp build; recall đo retrieval, catch phản ánh hiệu quả nghiệp vụ, không thay thế nhau.

**B3c – quy mô 100 triệu:** exact p99 18.859 ms trên 70,119 hàng; 100 triệu lớn hơn khoảng 1,426 lần. Phép nhân tuyến tính cho khoảng 26.9 s, vì exact phải tính khoảng cách trên toàn tập ứng viên và đọc nhiều dữ liệu hơn. Mô hình này bỏ qua cache, băng thông, song song và thay đổi phần cứng, nên chỉ dùng để bác bỏ giả định exact sẽ giữ 25 ms, không dùng làm dự báo chính xác. ANN giảm số ứng viên được duyệt nhưng phải đo recall/catch và p99 trên 100 triệu hàng.

**B3d – tuổi hồ sơ và độ tươi:** không có phép đo catch tách theo tuổi giao dịch/tuần trong các kết quả này, nên chưa thể định lượng catch khi fraud profile già đi. Hàng xóm cũ có thể không đại diện cho hành vi mới, khiến catch suy giảm dù recall@10 ổn định; cần báo cáo catch theo cohort tuổi và theo tuần, kèm drift. Insert lag p99 ≤2 s của lab chỉ bảo đảm giao dịch mới được đưa vào tập tra cứu nhanh, không bảo đảm nhãn gian lận mới hoặc mô hình đã cập nhật; phải phân biệt freshness của dữ liệu với freshness của nhãn/mô hình.

## Phần C: lọc theo chi nhánh và RLS

`branch.csv` có 3 mức share và 7 chế độ/mức. Bảng dưới ghi đủ các dòng cho ba chi nhánh; mọi probe truy vấn thường có `foreign_rows=0`.

| Share (chi nhánh) | Chế độ | Fill | Recall | p99 ms | Foreign rows | Plan |
|---:|---|---:|---:|---:|---:|---|
| 9.78% | post-filter | 0.396 | 0.3847 | 3.670 | 0 | HNSW index scan |
| 9.78% | iterative-strict | 1.000 | 0.9570 | 4.417 | 0 | HNSW index scan |
| 9.78% | iterative-relaxed | 1.000 | 0.9620 | 2.927 | 0 | HNSW index scan |
| 9.78% | exact-btree | 1.000 | 1.0000 | 19.780 | 0 | btree bitmap + sort |
| 9.78% | rls | 0.396 | 0.3847 | 6.684 | 0 | HNSW index scan |
| 9.78% | rls-iterative | 1.000 | 0.9570 | 7.218 | 0 | HNSW index scan |
| 9.78% | qdrant | 1.000 | 0.9967 | 6.654 | 0 | Filtered HNSW, xấp xỉ |
| 1.04% | post-filter | 0.045 | 0.0450 | 1.698 | 0 | HNSW index scan |
| 1.04% | iterative-strict | 1.000 | 0.9360 | 9.102 | 0 | HNSW index scan |
| 1.04% | iterative-relaxed | 1.000 | 0.9700 | 9.939 | 0 | HNSW index scan |
| 1.04% | exact-btree | 1.000 | 1.0000 | 4.611 | 0 | btree bitmap + sort |
| 1.04% | rls | 0.045 | 0.0450 | 6.708 | 0 | HNSW index scan |
| 1.04% | rls-iterative | 1.000 | 0.9360 | 17.059 | 0 | HNSW index scan |
| 1.04% | qdrant | 1.000 | 1.0000 | 6.448 | 0 | Payload-index exact |
| 0.20% | post-filter | 1.000 | 1.0000 | 1.678 | 0 | btree bitmap + sort |
| 0.20% | iterative-strict | 1.000 | 1.0000 | 3.552 | 0 | btree bitmap + sort |
| 0.20% | iterative-relaxed | 1.000 | 1.0000 | 5.104 | 0 | btree bitmap + sort |
| 0.20% | exact-btree | 1.000 | 1.0000 | 1.992 | 0 | btree bitmap + sort |
| 0.20% | rls | 1.000 | 1.0000 | 9.229 | 0 | btree bitmap + sort |
| 0.20% | rls-iterative | 1.000 | 1.0000 | 8.899 | 0 | btree bitmap + sort |
| 0.20% | qdrant | 1.000 | 1.0000 | 5.152 | 0 | Payload-index exact |

Nguồn: `results/branch.csv` (các dòng cho branch 1, 18, 95). Với `ef=40`, xấp xỉ kỳ vọng số điểm cùng chi nhánh trong 40 ứng viên là 40×share: 3.912 ở 9.78%, 0.416 ở 1.04%, 0.08 ở 0.20%; quy về fill (chia cho k=10) là 0.391, 0.042 và 0.008. Thực tế fill sau post-filter lần lượt 0.396, 0.045 và 1.0; mức 0.20% được planner chuyển sang btree exact, nên không áp dụng kỳ vọng HNSW đơn giản. `foreign_rows=0` chỉ chứng minh các probe cụ thể không trả hàng lạ; cần kiểm tra mọi đường truy cập, quyền và trạng thái connection.

Giao dịch viên ở chi nhánh 1% với post-filter/RLS thông thường chỉ nhận trung bình 0.45/10 hàng (fill và recall 0.045), thay vì đủ 10; iterative scan tiếp tục duyệt để đủ k. Planner chọn `btree bitmap + sort` cho share 0.20% (358 điểm), vì exact trên tập nhỏ rẻ; exact-btree ở 1.04% (1,864 điểm) cũng cho recall 1.0, còn ở 9.78% (17,605 điểm) p99 tăng tới 19.780 ms do distance+sort trên candidate set rộng hơn. Luật khởi điểm: exact khi cardinality chi nhánh ≤2,560 (mốc full-scan tham chiếu), trên đó dùng HNSW iterative với `ef=40`; nếu fill<1, recall dưới mục tiêu hoặc p99>25 ms thì tăng scan budget/chuyển exact và đo lại. Ngưỡng phụ thuộc phần cứng, không phổ quát.

`iterative-strict` giữ thứ tự khoảng cách trong quá trình quét; `iterative-relaxed` đạt recall cao hơn ở cả hai chi nhánh dùng HNSW (0.9620 so với 0.9570 ở 9.78%; 0.9700 so với 0.9360 ở 1.04%), p99 thấp hơn ở 9.78% (2.927 so với 4.417 ms) nhưng cao hơn ở 1.04% (9.939 so với 9.102 ms). Relaxed cho phép kết quả trung gian lệch thứ tự khoảng cách; nếu bỏ bước sắp xếp lại, thứ tự hàng xóm/điểm tính từ top-k có thể sai, làm thay đổi điểm fraud và catch. Vì vậy cần CTE `MATERIALIZED` rồi `ORDER BY distance` bên ngoài.

### C4. Leak tests

| Probe | Dòng thấy | Dòng chi nhánh khác | Kết luận |
|---|---:|---:|---|
| analyst + `SET LOCAL branch` | 1,864 | 0 | An toàn trong probe |
| Quên đặt branch | 0 | 0 | Fail-closed |
| Pool: request sau quên đặt, session SET cũ | 17,605 | 17,605 | Rò do session context còn sót |
| View superuser, invoker=false | 180,000 | 178,136 | Bỏ qua RLS |
| View `security_invoker=true` | 1,864 | 0 | Đã sửa |
| Hàm `SECURITY DEFINER` | 10 | 8 | Rò top-k |
| Hàm `SECURITY INVOKER` | 2 | 0 | Đã sửa; chỉ có 2 hàng sau policy |
| Role `BYPASSRLS` (ETL) | 180,000 | 178,136 | Toàn quyền bypass, phải kiểm soát/audit |

Nguồn: `results/leak-20261207-161729.json`. Bốn đường lách và kiểm thử CI riêng: (1) pool session leakage—chỉ đặt branch bằng `SET LOCAL` trong transaction; CI mượn lại cùng connection cho request A rồi request thiếu context/B, kỳ vọng request sau fail-closed 0 dòng. (2) view owner bypass—bắt buộc `security_invoker=true` hoặc cấm view không đạt; CI truy vấn view bằng role analyst trên hai branch và assert 0 foreign rows. (3) hàm `SECURITY DEFINER`—truy vấn tenant phải là `SECURITY INVOKER`, rà catalog function; CI gọi top-k qua role analyst với dữ liệu nhánh đối chứng và assert không có ID ngoại lai. (4) `BYPASSRLS`—role ứng dụng không được có attribute hoặc membership cấp quyền bypass; CI kiểm tra `pg_roles`/`pg_auth_members`, xác nhận app role không thể `SET ROLE` sang ETL/superuser rồi chạy probe RLS.

Qdrant tính exact cho share 1.04% (1,864 điểm) và 0.20% (358 điểm), đều dưới `full_scan_threshold≈2,560`; ở 9.78% (17,605 điểm) dùng filtered HNSW xấp xỉ, recall 0.9967. Đây gần với luật C2: exact khi candidate set nhỏ, ANN khi lớn, dù ngưỡng Qdrant là cơ chế riêng. Để bắt buộc filter, chỉ cho ứng dụng gọi một gateway/service nội bộ có API lấy branch từ JWT đã xác thực, không nhận `branch_id` tùy ý từ body; gateway luôn thêm filter `branch_id`, kiểm tra collection/payload index và có CI gửi request không filter/cross-branch phải bị từ chối. Giá phải trả: thêm gateway và kiểm tra token, phụ thuộc đường gọi duy nhất, quản lý payload index/consistency, cùng service Qdrant thứ hai cần backup, audit, phân quyền và khôi phục riêng (`results/branch.csv`).

## Phần D: cuộc đua giờ cao điểm

Leaderboard tốt nhất: `2A202603376`, `pg-halfvec`, `ef_search=20`; QPS 2,839.7, p99 16.43 ms, recall 0.9044, ghosts 0, write ratio 0.996, RAM 1,020.0 MB, index 185.6 MB, `slo_met=True` (`results/leaderboard.csv`). Chi tiết: `results/race-2A202603376-pg-halfvec-20261207-171410.json`.

`insert_lag_p99_s=1.304` · `erasure_lag_p99_s=1.280` · `write_ratio=0.996`. Sáu check trong race JSON đều true: recall, p99, không lỗi, không ghost, freshness, writes kept up.

1. Chọn `pg-halfvec` để giảm footprint vector/index và vẫn giữ recall qua ngưỡng: Cohere sweep ghi `size_mb` 185.6 MB so với 371.1 MB của pg-hnsw, recall 0.9073 ở `ef_search=20`; lượt churn `pg-hnsw ef=20` có recall 0.8998 và p99 35.33 ms, còn `pg-halfvec ef=20` có các lượt recall 0.9030/0.9065 cùng p99 17.55/15.91 ms. Đây là lý do chọn half precision với ef 20 (`results/sweep.csv`, cột `size_mb`; churn JSON).
2. Chọn `ef_search=20` thay vì 40 vì sweep có QPS 2,993.5 ở recall 0.9073; `ef=40` nâng recall lên 0.9552 nhưng giảm QPS còn 2,268.0. Churn `ef=20` đạt recall 0.9030/0.9065, trong khi `ef=40` đạt 0.9513 nhưng hai lượt có p99 20.18 và 33.45 ms, insert lag 3.485/9.022 s, đều không đáp ứng toàn bộ SLO. `ef=20` cân bằng QPS với ngưỡng recall và giữ dư địa latency/freshness tốt hơn trong các lượt hợp lệ.
3. Chọn halfvec thay vì VectorChord: `pg-vchordrq probes=20` ở conc=8 đạt p99 23.96 ms nhưng chỉ 1,008.8 QPS; ở conc=16 còn 1,169.4 QPS, p99 39.8 ms. `probes=15` ở conc=16 có p99 31.29 ms. Hai lượt `pg-halfvec ef=20` ở conc=16 lần lượt đạt 2,614.5/2,841.4 QPS và p99 17.55/15.91 ms. Dù VectorChord build Cohere nhanh hơn, các lượt tải cao này không đạt ngưỡng p99 (`churn-pg-vchordrq-*.json`, `churn-pg-halfvec-*.json`).
4. Không chọn Qdrant `qd-int8`: ở conc=16, `ef=64` có recall 0.9507/0.9483/0.9523, QPS 1,533.6/1,490.6/1,099.9 và p99 26.49/25.14/42.98 ms; `ef=32` đạt QPS 1,700.3 nhưng recall 0.9105, p99 30.04 ms. Mọi lượt qd-int8 đều ghi lỗi client (2–9 lỗi ở ef64, 4 ở ef32), nên không đạt điều kiện không lỗi. Lượt conc=8 riêng có ef64 recall 0.9528, QPS 1,059.8, p99 21.69 ms và 8 lỗi; không gộp lượt này vào so sánh conc=16.
5. Chọn `pg-halfvec ef=20` vì `ef=40` churn hụt freshness (insert lag p99 3.485/9.022 s), còn pg-hnsw `ef=20` hụt recall/latency (0.8998, 35.33 ms). Tuy nhiên recall race 0.9044 chỉ cao hơn ngưỡng 0.90 đúng 0.0044; build lại trên máy giảng viên có thể dao động theo seed, phần cứng và tải, như chênh recall ở B3b. Vì vậy đây là lựa chọn sát biên cần xác nhận trên race lại, không phải biên an toàn. Race hiện tại đạt sáu check; ở branch share 1.04% phải bật RLS iterative (fill 1.0, recall 0.936), vì post-filter chỉ fill 0.045.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất:** pgvector trong Postgres sẵn có với `halfvec`, bật iterative scan cho truy vấn chi nhánh. Race đạt QPS 2,839.7, p99 16.43 ms, recall 0.9044, không ghost, insert lag 1.304 s và write ratio 0.996; PaySim exact catch@1% FPR 0.8915 (chưa đo catch ANN); ở share 1.04%, RLS iterative fill 1.0/recall 0.936 so với post-filter 0.045 (`leaderboard.csv`, race JSON, `fraud.csv`, `branch.csv`).

- **Cô lập:** RLS + `FORCE ROW LEVEL SECURITY`, app role `NOBYPASSRLS`, branch context bằng `SET LOCAL`, view `security_invoker=true`, hàm `SECURITY INVOKER`; audit ETL. Pool session, view owner, `SECURITY DEFINER` và `BYPASSRLS` đều lộ dữ liệu trong leak tests. Superuser vẫn bypass, nên cần giới hạn quyền và test CI theo từng đường.
- **Dữ liệu/xoá:** NĐ 356/2025 Điều 4 khoản 1 điểm k xếp thông tin thẻ/giao dịch/tài chính là nhạy cảm. Luật 91/2025 Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3, 5 quy định quyền xoá, ngoại lệ Điều 19, xoá an toàn và thông báo nếu không xoá được. NĐ 356 Điều 5 khoản 4 quy định 20 ngày (phản hồi 2 ngày; tối đa 30 ngày khi cần bên xử lý/bên thứ ba, có điều kiện gia hạn). Tra `customer_id` qua lineage để xoá bản ghi, vector và index-visible row; race erasure lag p99 1.280 s, dưới mốc 20 ngày. VACUUM chỉ tái sử dụng dead tuples, không chứng minh ghi đè vật lý; quản lý thêm WAL/replica/backup. Ngoại lệ lưu hồ sơ phải do bộ phận có thẩm quyền xác định; nếu phải giữ, cách ly bản gốc và loại vector khỏi phục vụ.
- **TT 09/2020:** chọn phân loại vector là **thông tin cá nhân** theo Điều 4 khoản 3 vì liên kết được với giao dịch qua `customer_id`; không xếp vào “thông tin bí mật” khoản 4 trong thiết kế này. Do đó Điều 8 khoản 3 về mã hoá thông tin bí mật không tự phát sinh chỉ từ lựa chọn “thông tin cá nhân”; vẫn phải bảo vệ theo quy định dữ liệu cá nhân và chính sách ngân hàng, và mã hoá nếu phân loại nội bộ/đánh giá chính thức xác định là thông tin bí mật. Giả định hệ thống 24/7 thuộc ít nhất cấp 3, Điều 5 khoản 4 điểm c; từ 10 triệu khách có thể là cấp 4, điểm b, lấy cấp cao nhất theo khoản 7. Chủ hệ thống cần xác nhận cấp độ và hiệu lực văn bản sửa đổi. Áp dụng Điều 20, 22, 26, 28 về tách môi trường, backup/restore, log và quyền tối thiểu. Postgres dùng chung backup/RLS/audit; Qdrant cần kiểm soát và khôi phục riêng.
- **Rollback – Điều 41:** dựng index mới song song, dual-write insert/delete, shadow-compare catch, recall, fill và p99; giữ index/cấu hình cũ để chuyển route về trong mục tiêu 5 phút (chưa đo). Tiếp tục đồng bộ xoá sau rollback, ghi nhận, kiểm thử và phê duyệt thay đổi.
- **Giới hạn:** PaySim 100K, Cohere là proxy; closed-loop **đánh giá thấp** đuôi latency do coordinated omission; chỉ một máy. Ở cùng conc=16, qd-int8 `ef=64` p99 dao động 25.14–42.98 ms giữa các lượt; kết quả không chứng minh tải production hay kết luận pháp lý.

## Ghi chú dùng AI

Đã dùng OpenAI Codex (GPT-6) để đọc hướng dẫn, đối chiếu số liệu trong `results/`, tính toán và biên tập nội dung báo cáo. Tôi kiểm tra lại các số bằng cách đối chiếu từng bảng/JSON được dẫn, tự chọn giả định ngân sách và kiến trúc, và chịu trách nhiệm về kết luận cùng phân loại/giữ/xoá dữ liệu và rollback.
