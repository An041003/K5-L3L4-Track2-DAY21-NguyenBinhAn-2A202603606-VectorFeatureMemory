# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Bình An · MSSV: 2A202603606 · Mã học viên: `hv2A202603606`

Máy đo: Intel Core i7-11850H @ 2.50GHz; 8 physical cores / 16 logical CPU; RAM 15.20 GiB; Docker 16 vCPU / 7.36 GiB; Python 3.12.10; OS Windows-11-10.0.26300-SP0; compose: `compose.yaml`.

Đo ngày 07/12/2026, không có container ngoài lab. CP0: checksum Cohere/PaySim khớp, agreement@10=1.0; bank-prepare tái tạo đúng checksum. Fraud rate PaySim/generated=0,00296/0,00297; KS log-amount legit/fraud=0,0053/0,0324; transfer share=0,1924/0,19. Đây là output CP0 ghi lại, tái tạo được bằng bank-prepare, không phải kiểm định độ trung thực tuyệt đối.

Môi trường tiếp tục CP4: PGHOSTADDR=127.0.0.1 để tránh kết nối localhost bị treo; OPENBLAS_NUM_THREADS, OMP_NUM_THREADS, MKL_NUM_THREADS và NUMEXPR_NUM_THREADS đều bằng 1 cho client Python. Không đổi frozen, 16 client, 60 s, tốc độ ghi/xóa, cpuset hay SLO. Docker đã restart trước các lượt tiếp tục.

## Phần A: Ngân sách SLO
**A1.** Ngân sách thiết kế (ước lượng, không phải benchmark):

| Bước | ms | Lý do |
| --- | --- | --- |
| Mạng/gateway | 15 | Nhận và phản hồi |
| Feature lookup | 10 | Đọc feature trước giao dịch |
| Rule engine | 10 | Hard rule |
| Tra vector | 25 | p99 giới hạn |
| Model/scoring | 20 | Tính điểm |
| Decision + log | 10 | Ghi quyết định |
| Dự phòng | 10 | Jitter/hàng đợi |

Tổng 100 ms; p99 phản ánh đuôi độ trễ mà trung bình che khuất; các p99 thành phần không cộng thành p99 end-to-end một cách chính xác, cần đo toàn luồng.

**A2.** Exact PaySim: p50=17.394 ms, p99=35.786 ms (results/fraud.csv, index=none, ts=2026-12-07 15:38:40). Exact đã vượt ngân sách, cần ANN hoặc tối ưu; ngoại suy tuyến tính thô từ 70.119 dòng: ngưỡng 25 ms ≈ 48.985 dòng, 100 triệu dòng ≈ 51.036 ms. Đây là ước lượng, chưa tính cache, RAM, concurrency và băng thông.

**A3.** đầu gối quanh 8 client, nhận rõ khi tăng lên 16 (QPS không tăng, mean gần gấp đôi); results/ramp.csv và ramp.png. Kiểm Little:

| conc | QPS | mean ms | p99 ms | L báo cáo | QPS×mean/1000 |
| --- | --- | --- | --- | --- | --- |
| 1 | 332.5 | 3.01 | 6.2 | 1.0 | 1.001 |
| 2 | 717.5 | 2.79 | 5.83 | 2.0 | 2.002 |
| 4 | 1331.9 | 3.0 | 5.91 | 4.0 | 3.996 |
| 8 | 1844.0 | 4.34 | 10.4 | 8.0 | 8.003 |
| 16 | 1820.8 | 8.79 | 20.43 | 16.0 | 16 |
| 32 | 1822.8 | 17.57 | 37.64 | 32.03 | 32.03 |
| 64 | 1798.8 | 35.66 | 90.83 | 64.15 | 64.15 |

Điểm nhanh nhất còn đạt SLO: conc=8, QPS=1844.0, p99=10.4 ms. Giả định 1 query/TPS, tải đều: ceil(2000/1844.0)=2 replica; dự phòng 20% công suất: 2. Phải đo lại dưới open-loop và tải ghi.


Dòng ramp lỗi lúc 15:47:15 (QPS=0, errors=1, NaN) được giữ nguyên trong ramp.csv nhưng loại khỏi phân tích capacity; bảng lấy lượt đầy đủ sau khi dùng IPv4. [Biểu đồ ramp](../results/ramp.png).

## Phần B: Index và đánh đổi
**B1.** Điểm QPS cao nhất trong các điểm recall ≥0,90, lỗi=0 (results/sweep.csv, trung vị khi lặp; không đồng nhất với chi phí tiền). Xem results/pareto.png.

| Engine | Build | Build s | MB | RAM MB | Search | Recall | QPS | p99 ms |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pg-hnsw | (default) | 108.5 | 371.1 | 889 | ef_search=40 | 0.9562 | 1922 | 9.105 |
| pg-vchordrq | (default) | 15.8 | 394.4 | 917.9 | probes=9 | 0.9009 | 1704 | 11.31 |
| qd-int8 | (default) | 8.1 | 1042 | 570.2 | ef=64 | 0.9501 | 2699 | 6.79 |

HNSW/VectorChord tỷ số thời gian build=6.867×. IVF + RaBitQ giảm phép so sánh nhờ cụm và mã nén, đánh đổi lỗi xấp xỉ và probes/rerank; HNSW dùng đồ thị, tốn RAM. Halfvec lý thuyết giảm một nửa payload float32 (không tính graph/metadata); không đo halfvec thì không kết luận dung lượng thực. Qdrant int8 giảm payload mã hoá, giữ bản gốc nếu rescore.

**B2.** pg-hnsw default, ef_search=40, 8 client: QPS [1937.2, 1945.5, 1906.1]; recall [0.9562, 0.9562, 0.9562]; range QPS/mean=2.042%. Chênh lệch nhỏ hơn dao động này chưa đáng tin; so nhiều lần ở cùng tải, tốt hơn dùng khoảng tin cậy.


B1 chỉ dùng điểm errors=0; các dòng lỗi khởi tạo vẫn có trong CSV (HNSW ef20; Qdrant ef16/32/128), không dùng làm ứng viên. Điểm probes=9 sát ngưỡng recall, cấu hình race dùng probes=10 sau churn. MB của PG là index; MB của Qdrant là toàn collection, không so như cùng phạm vi dung lượng. Build Qdrant là thời gian đợi optimizer sau upload, không phải toàn bộ quá trình. [Pareto](../results/pareto.png).

**B3.** PaySim, trung vị theo index/build/search (fraud.csv, 33 dòng). H16: m=16/ef_construction=64; H4: m=4/ef_construction=16; IVF: lists=265.

| Cấu hình | n | Recall | Fill | Catch@1% | AUC | p99 ms |
| --- | --- | --- | --- | --- | --- | --- |
| exact | 1 | 1 | 1 | 0.8915 | 0.9796 | 35.79 |
| H16 ef=5 | 3 | 0.481 | 0.5006 | 0.8723 | 0.9644 | 2.045 |
| H16 ef=10 | 3 | 0.944 | 1 | 0.8829 | 0.9763 | 2.289 |
| H16 ef=20 | 3 | 0.9491 | 1 | 0.884 | 0.9771 | 3.028 |
| H16 ef=40 | 3 | 0.9531 | 1 | 0.8864 | 0.9779 | 3.123 |
| H16 ef=100 | 3 | 0.9575 | 1 | 0.8878 | 0.9787 | 3.577 |
| H4 ef=5 | 3 | 0.4319 | 0.5003 | 0.8462 | 0.9564 | 2.507 |
| H4 ef=10 | 3 | 0.8002 | 1 | 0.8632 | 0.9718 | 2.197 |
| H4 ef=20 | 3 | 0.8156 | 1 | 0.8701 | 0.9736 | 2.507 |
| H4 ef=40 | 3 | 0.8286 | 1 | 0.8756 | 0.9747 | 2.355 |
| IVF probes=1 | 1 | 0.8755 | 0.9993 | 0.8882 | 0.9767 | 2.331 |
| IVF probes=2 | 1 | 0.9791 | 0.9998 | 0.8909 | 0.9793 | 2.11 |
| IVF probes=4 | 1 | 0.9981 | 1 | 0.8915 | 0.9796 | 3.218 |
| IVF probes=8 | 1 | 0.9999 | 1 | 0.8915 | 0.9796 | 3.712 |
| IVF probes=32 | 1 | 1 | 1 | 0.8915 | 0.9796 | 9.978 |


- **B3a.** ef=5 có fill khoảng 0,5 do budget ứng viên nhỏ hơn k=10, không cần có exception. Monitor fill, empty-result rate, recall theo tenant và catch@FPR.
- **B3b.** ef=5: H16 giảm recall/catch so với exact 51,90/1,92 điểm %, H4 giảm 56,81/4,53 điểm %. Catch H16 ba build: 0,8844/0,8643/0,8723; H4: 0,8462/0,8323/0,8635. Chênh trung vị 2,61 điểm % nhỏ hơn range H4 3,12 điểm %: chưa đủ khẳng định khoảng cách ổn định. Recall đo khoảng cách, catch phụ thuộc nhãn và trọng số; giảm ef và giảm m không làm mất cùng hàng xóm fraud. Cần SLO trên cả hai.
- **B3c.** Exact đang vượt 25 ms; ANN mua headroom và khả năng scale. 100M cần xét RAM, partition/shard và đo lại; không dùng ngoại suy A2 như benchmark.
- **B3d.** Fraud rate tuần 0/4 là 0,00225/0,02815 (CP0). Bộ nhớ cũ có thể giảm catch; nhãn đến trong 2 s chưa chứng minh chống drift. Monitor theo thời gian/cohort, cập nhật nhãn, revalidate và TTL; chia theo thời gian, chỉ dùng feature trước giao dịch.

## Phần C: Lọc chi nhánh và RLS
branch.csv có 42 dòng (hai lượt). Bảng lấy lượt hai; mỗi ô fill/recall/p99 ms. Plan: H=HNSW, B=btree bitmap + sort, Q=Qdrant filtered HNSW, A=Qdrant payload-index exact; thứ tự branch 1/18/95.

| Mode | 1 (9,78%) | 18 (1,04%) | 95 (0,20%) | Foreign | Plan |
| --- | --- | --- | --- | --- | --- |
| post-filter | 0.399/0.382/3.266 | 0.046/0.0457/1.962 | 1/1/2.721 | 0/0/0 | H/H/B |
| iterative-strict | 1/0.9477/3.563 | 1/0.938/50.72 | 1/1/3.094 | 0/0/0 | H/H/B |
| iterative-relaxed | 1/0.9527/3.041 | 1/0.9673/15.55 | 1/1/2.574 | 0/0/0 | H/H/B |
| exact-btree | 1/1/22.36 | 1/1/4.718 | 1/1/4.016 | 0/0/0 | B/B/B |
| rls | 0.399/0.382/7.639 | 0.046/0.0457/8.653 | 1/1/7.183 | 0/0/0 | H/H/B |
| rls-iterative | 1/0.9477/11.92 | 1/0.938/57.23 | 1/1/9.131 | 0/0/0 | H/H/B |
| qdrant | 1/0.9967/3.174 | 1/1/3.365 | 1/1/3.401 | 0/0/0 | Q/A/A |


**C1.** E[fill]≈min(1,40×share/10): 0,391/0,042/0,008; post-filter và RLS đo 0,399/0,046/1,0. Công thức giả định candidate độc lập; branch 95 dùng btree nên không áp dụng kỳ vọng HNSW. Ở 1% có thể không có hàng, dù foreign=0: phải kiểm fill/recall và isolation cùng lúc.

**C2.** Branch 95 dùng btree, recall=1. Exact-btree branch 10% có p99 hai lượt 25,644/22,362 ms; 1% là 6,044/4,718 ms. Đề xuất exact cho nhóm nhỏ khoảng ≤1% trên tập này, iterative cho nhóm lớn khi đủ recall/fill/SLO. Cutoff theo số hàng, planner và phân bố thực; đo thêm exact dưới role ứng dụng vì exact-btree ở đây chạy superuser.

**C3.** 1%: strict recall 0,938, p99 hai lượt 52,471/50,717 ms; relaxed recall 0,9673, p99 11,104/15,552 ms, fill đều 1. Relaxed mở rộng hiệu quả hơn ở đây nhưng mất bảo đảm thứ tự: MATERIALIZED CTE, ORDER BY distance (+0 khi cần) rồi LIMIT; quên sort có thể sai top-k. RLS iterative vẫn p99=57,225 ms ở lượt hai, nên chưa đạt latency cho nhánh này.

**C4.** results/leak-20261207-162400.json: 8/8 pass nghĩa là đúng kỳ vọng thử nghiệm, bao gồm các đường rò cố ý.

| Probe | Visible | Foreign | Ý nghĩa |
| --- | --- | --- | --- |
| Analyst + SET LOCAL | 1864 | 0 | không rò |
| Thiếu context | 0 | 0 | rỗng, fail-closed |
| Pool SET session | 17605 | 17605 | rò cố ý |
| Owner view | 180000 | 178136 | rò cố ý |
| Invoker view | 1864 | 0 | không rò |
| SECURITY DEFINER | 10 | 8 | rò cố ý |
| SECURITY INVOKER | 2 | 0 | không rò |
| ETL BYPASSRLS | 180000 | 178136 | rò cố ý |


Đề xuất CI cho bốn đường lách (chưa triển khai production): (1) SET LOCAL trong transaction, reset pool; test A rồi B cùng connection, B thiếu context phải rỗng, có context chỉ B. (2) security_invoker=true; test analyst B qua view không thấy A. (3) SECURITY INVOKER, revoke EXECUTE definer không cần thiết; test foreign=0 và kiểm fill. (4) service NOBYPASSRLS, ETL tách credential/audit; CI kiểm pg_roles và membership, credential app không được dùng quyền ETL. FORCE RLS không chặn superuser; branch do server xác thực.

**C5.** Qdrant: 17.605 hàng khớp dùng HNSW; 1.864/358 hàng dùng payload exact. Threshold 100 KB≈2.560 vector 10 chiều float32 (txstore.py), tương tự chọn exact khi tập khớp nhỏ. Gateway xác thực JWT, tự AND mandatory branch filter, từ chối thiếu claim và chặn client nối trực tiếp. Test search/scroll/get/delete/batch; đổi lại thêm hop, vận hành và kiểm mọi API.

## Phần D: Giờ cao điểm
Các churn dùng đúng 16 client, 60 s, 50 insert/s và 4 customer erase/s; giữ mọi kết quả trượt (churn-*.json). Qdrant có 16 lỗi khởi tạo client muộn; giới hạn thread nền chưa khắc phục được.

| Churn engine/search | Recall | p99 ms | Insert lag s | Lỗi/write ratio | Gate trượt |
| --- | --- | --- | --- | --- | --- |
| qd-int8 ef=64 | 0.9521 | 14.3 | 0.8876 | 16/0.9958 | errors |
| pg-hnsw ef_search=40 | 0.9538 | 19.21 | 20.65 | 0/0.8667 | fresh,writes |
| qd-int8 ef=64 | 0.9498 | 13.16 | 0.2478 | 16/0.9958 | errors |
| pg-vchordrq probes=12 | 0.9267 | 29.94 | 0.1001 | 0/0.9958 | p99 |
| pg-vchordrq probes=10 | 0.9108 | 24.93 | 0.09549 | 0/0.9958 | đạt |


Lượt chính thức 1/3, mã hv2A202603606; engine pg-vchordrq, build default (opt rỗng), probes=10; leaderboard.csv ts=2026-12-07 17:06:27, [JSON race](../results/race-hv2A202603606-pg-vchordrq-20261207-170627.json). Không chạy thêm sau lượt đạt; điểm chính thức và thứ hạng do giảng viên replay.

| Chỉ số | Kết quả | Gate |
| --- | --- | --- |
| QPS / score | 1606.2 / 1606.2 | chỉ tính khi đủ 6 gate |
| Recall | 0.9108 | ≥0,90 |
| p99 ms | 24.14 | ≤25 |
| Insert lag p99 s | 0.097 | ≤2 |
| Erasure lag p99 s | 0.077 | báo cáo thêm |
| Write ratio | 0.996 | ≥0,95 |
| Errors / ghost | 0 / 0 | 0 / 0 |


Đủ sáu checks bằng số chưa làm tròn; write ratio thật=0,995833 (2.995/3.000 insert, 239/240 khách xóa), không suy từ số đã làm tròn. Khoảng dư p99 khoảng 0,86 ms và recall 0,0108 còn ít; một số cửa sổ 5 s vượt 25 ms dù p99 toàn lượt đạt. Chưa chứng minh ổn định dưới open loop hoặc replay máy khác.

Năm cơ sở chọn cấu hình:

1. A2 exact PaySim p99=35,786 ms vượt ngân sách, cần tối ưu lookup và kiểm catch.
2. A3 HNSW từ 8 lên 16 client: QPS 1.844→1.820,8, p99 10,4→20,43 ms; phải rehearsal đúng 16 client kèm ghi/xóa.
3. B sweep VectorChord probes10 lượt tiếp tục recall=0,9106, QPS=1.631,8; probes12 churn p99=29,944 ms, giảm probes10 mới đạt.
4. B3 catch exact=0,8915; không gán catch PG HNSW PaySim cho VectorChord Cohere. Phải đo catch riêng trước chọn production.
5. C branch 1% RLS fill=0,046 và RLS iterative fill=1; gate chất lượng/isolation vẫn cần riêng vì race không đo rò chi nhánh.

## Phần E: Memo hội đồng rủi ro (đề xuất có điều kiện)
**Lựa chọn.** Ưu tiên Postgres sẵn có cho feature memory: exact theo nhánh nhỏ, HNSW iterative khi tập khớp lớn và đã đo bằng role ứng dụng. VectorChord là ứng viên scale, chưa đủ bằng chứng duyệt production.

**Số đo.** Race VectorChord probes10: 1606.2 QPS, p99 24.14 ms, recall 0.9108; PaySim HNSW m16/ef100 catch@1% trung vị 0,8878, recall 0,9575 (fraud.csv); branch 1% RLS iterative fill=1 (branch.csv). Chưa đo catch cho VectorChord: PaySim L2 10 chiều và Cohere cosine 768 chiều khác bài toán; phải đo bổ sung. Khoảng dư race nhỏ (D).

**Cô lập.** FORCE RLS với role thường, SET LOCAL, invoker view/function; đã tái hiện pool context, owner view, definer và BYPASSRLS (C4). Tách ETL và audit; xác thực branch phía server. Nếu tách Qdrant cần gateway bắt buộc filter, không cho client nối trực tiếp.

**Xóa và nhạy cảm.** Giả định vector còn liên kết customer_id, đề xuất bảo vệ như dữ liệu nhạy cảm theo NĐ 356 Điều 4(1)(k), 4(2); không mặc định embedding khử nhận dạng. Luật 91 Điều 4(1)(d), 14(1-3,5), 19(1)(b): quyền xóa có điều kiện, xóa an toàn và thông báo khi có lý do chính đáng không thể xóa. NĐ 356 Điều 5(4): phản hồi 2 ngày làm việc, thực hiện 20 ngày; bên thứ ba 30 ngày, gia hạn tối đa một lần/20 ngày có lý do. Lineage phải dẫn tới index, DB, cache, replica và backup. Erasure p99=0.077 s chỉ đo sau lệnh kỹ thuật; so với 20 ngày cần kiểm quy trình tiếp nhận, phê duyệt và backup chưa được đo. Tombstone chặn retrieve; VACUUM/optimizer không chứng minh chống phục hồi vật lý. Nếu pháp chế xác nhận ngoại lệ Điều 19 hoặc nghĩa vụ luật chuyên ngành, cách ly hồ sơ cần giữ trong kho hạn chế, không tiếp tục dùng vector online ngoài mục đích hợp pháp; chưa xác định thời hạn chuyên ngành.

**Vận hành.** Giả định lookup phục vụ 24/7, không chấp nhận dừng ngoài kế hoạch: đề xuất cấp 3 theo TT 09 Điều 5(4)(c), rà cấp 4 nếu ≥10 triệu khách (5(5)(b)); cần thẩm định chính thức. Đề xuất thông tin hạn chế tiếp cận, mã hóa lưu/truyền, DLP (Điều 4,8). Từ cấp 3: backup trong 24 giờ, offsite ngày làm việc sau, thử restore hằng năm (22); log tập trung ≥3 tháng online, ≥1 năm backup, admin không tự sửa log (26); service account có chủ, least privilege, quản trị qua trung gian (28,30). Thêm hệ thống cần thiết kế an toàn, kiểm thử/phê duyệt và phương án khôi phục riêng (37,41,42).

**Rollback và giới hạn.** Blue/green index + version feature, dual-write có lineage; đổi routing về bản cũ nếu catch/fill/SLO giảm, replay deletion để không hồi sinh bản ghi. Mục tiêu ≤5 phút chưa đo; vector lỗi phải fallback theo risk policy. PaySim mô phỏng; Cohere chỉ proxy; closed loop có coordinated omission; 100K vừa RAM, load generator chung host. Cần open loop, drift replay, catch riêng và erase/restore drill.

Nguồn chính thức đối chiếu 07/12/2026: [Luật 91](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/7/91qh.signed.pdf), [NĐ 356](https://congbaocdn.chinhphu.vn/180507251028987904/2026/1/17/356signed-1768638052103952849513.pdf), [TT 09](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm). TT 09 hết hiệu lực một phần; không viện dẫn Điều25 đã bị bãi bỏ theo [TT 50 Điều 22(6)](https://datafiles.chinhphu.vn/cpp/files/vbpq/2024/11/50-nhnn.pdf).

## Ghi chú dùng AI
ChatGPT/Codex hỗ trợ setup, chạy lệnh, gỡ lỗi môi trường, phân tích và soạn báo cáo. Đã đối chiếu CSV/JSON, sáu gate chưa làm tròn, phép tính, frozen và labkit; số đo do lab.py nguyên bản sinh trên máy này. Các quyết định kiến trúc là giả định/đề xuất, chưa được ngân hàng thẩm định.
