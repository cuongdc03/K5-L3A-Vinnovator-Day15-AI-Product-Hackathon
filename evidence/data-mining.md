# Đào data — cách đếm và kết quả

> Điền ở guide bước 1.2. Ôn lại: ngày 2, ngày 6 · lab ngày 2, lab ngày 6.
> Không đào data thì xoá file này. Script / công thức đếm để trong repo (vd `evidence/count.py` hoặc ghi công thức Sheets ngay dưới), người khác chạy lại phải ra cùng số.
> Repo chỉ chứa số đã tổng hợp và vài dòng ví dụ — không chép lại nguyên file data.

## 1. Cách đếm — viết TRƯỚC khi chạy

*Viết 27/11/2026, 15:05, trước khi đọc review nào.*

- Data dùng: review công khai trên Google Maps của hai khu vui chơi. Mở trang review, sắp theo **"Mới nhất"**, lấy lần lượt từ trên xuống:
  - **Sun World Bà Nà Hills** (Đà Nẵng): 60 review;
  - **VinWonders Phú Quốc**: 60 review.
  - Khoảng ngày: từ review mới nhất lúc đọc (27/11/2026) lùi về tới review thứ 60 của mỗi khu. Ngày cũ nhất ghi vào §3 sau khi đọc xong.
- Lọc gì:
  - **Không** lọc theo số sao, **không** lọc theo ngôn ngữ.
  - **Bỏ** review chỉ chấm sao, không có chữ: lướt qua, không tính vào N. Ghi số review đã bỏ vào §3.
- Chia việc: 4 người, mỗi người 30 review (người 1–2: Bà Nà; người 3–4: VinWonders Phú Quốc, theo thứ tự trên trang).
- Đếm gì: số review có **≥1 nhãn thuộc nhóm "vỡ kế hoạch"**: lỡ show · xếp hàng làm hỏng thứ tự hoặc mất điểm định chơi · không kịp chơi hết điểm đã định · vượt ngân sách so với dự tính. Định nghĩa từng nhãn chốt ở §2, sau khi cả nhóm đọc thử 30 review đầu; mỗi nhãn có một câu định nghĩa.
- Trên tập nào: 120 review có chữ, đã gắn nhãn.
- **Mẫu số là gì:** N = mọi review có chữ đã đọc và gắn nhãn (mục tiêu 120), **kể cả review không liên quan**. Một review có nhiều nhãn vẫn chỉ đếm 1 lần trong x.
- Bảng gắn nhãn: `evidence/reviews.csv`, mỗi dòng gồm `khu, ngay, sao, trich, nhan, nguoi_gan`. Trích tối đa 2 câu. **Không chép tên người viết review.** Ghi link trang review và ngày xem ở §3.
- Script / công thức: `evidence/count.py` đọc `evidence/reviews.csv`, in x/N (y%) cho nhóm "vỡ kế hoạch" và cho từng nhãn, tách theo khu.

## 2. Đọc trước, đếm sau

Đã đọc __ dòng đầu và từ điển cột. Các *kiểu* hành vi thấy được (trước khi định nghĩa thứ cần đếm):
- __
- __

## 3. Kết quả

| Đếm gì | x / N | % | Ghi chú |
|---|---|---|---|
| | | | |
| | | | |

Ghi dạng "x/N (y%)". "Nhiều bạn…" không phải số.

## 4. ≥5 ví dụ cụ thể (mã dòng / mã đã ẩn danh, không đoán ai là ai)

1.
2.
3.
4.
5.

## 5. Giới hạn của data

Data cho biết người ta **làm gì**, không cho biết **vì sao**. Thiếu gì, lệch về phía nào: __
→ Kiểm lại bằng phỏng vấn / khảo sát nào: __
