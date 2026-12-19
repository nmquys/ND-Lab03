# ND-Lab03 – GreenMart Retail Network

Bài thực hành môn **Network Design**: VLAN, trunk 802.1Q, Inter-VLAN (SVI trên MLS1 + router-on-a-stick trên R2), static / summary / floating static route trong Cisco Packet Tracer.

Mô hình **GreenMart** theo file *Requirements* (không dùng địa chỉ bài mẫu EduNet). Cách làm CLI lấy mẫu từ *Instruction* Bước 8–9 (ROAS) và Bước 14 (MLS + SVI).

## Nội dung repository

| File | Mô tả |
| --- | --- |
| `22110179_NguyenMinhQuy_ND-Lab03.pdf` | Báo cáo (Predict → Build → Configure → Verify → Failover → Explain) |
| `22110179_NguyenMinhQuy_ND-Lab03.pkt` | File Packet Tracer (dựng theo `configs/Cabling.txt` rồi dán CLI) |
| `configs/` | Running-config từng thiết bị + bảng PC/cáp |
| `report_assets/` | Hình topology tham chiếu |

## Thiết bị (13)

- R1, R2: Cisco **2911**
- MLS1: Cisco **3560-24PS**
- SW-A, SW-B: Cisco **2960-24TT**
- 8 PC-PT: PC-SA1, PC-WH1, PC-OF1, PC-OF2, PC-SA2, PC-BS1, PC-BS2, PC-BC1

## Tóm tắt địa chỉ

| Segment | VLAN | Mạng | Gateway |
| --- | --- | --- | --- |
| SALES | 10 | 10.10.10.0/24 | 10.10.10.1 (MLS1 SVI) |
| WAREHOUSE | 20 | 10.10.20.0/24 | 10.10.20.1 |
| OFFICE | 30 | 10.10.30.0/24 | 10.10.30.1 |
| MANAGEMENT | 99 | 10.10.99.0/24 | 10.10.99.1 |
| BR-SALES | 110 | 10.20.110.0/24 | 10.20.110.1 (R2 G0/0.110) |
| BR-CASHIER | 120 | 10.20.120.0/24 | 10.20.120.1 |
| BR-MGMT | 199 | 10.20.199.0/24 | 10.20.199.1 |
| NATIVE | 999 | — | — |
| MLS1–R1 | — | 172.31.0.0/30 | MLS1 `.1` / R1 `.2` |
| WAN chính | — | 172.31.0.4/30 | R1 `.5` / R2 `.6` |
| WAN dự phòng | — | 172.31.0.8/30 | R1 `.9` / R2 `.10` |

Routing: MLS1 `ip route 0.0.0.0 0.0.0.0 172.31.0.2`; R1 summary `10.10.0.0/16` và `10.20.0.0/16` + floating AD 10; R2 summary `10.10.0.0/16` + floating AD 10.

## Cách chạy lại

1. Mở Cisco Packet Tracer → Options → Preferences → **Always Show Port Labels**.
2. Kéo đúng model, đặt Display Name, đấu cáp theo `configs/Cabling.txt`.
3. Dán lần lượt `configs/MLS1.txt`, `SW-A.txt`, `SW-B.txt`, `R1.txt`, `R2.txt` vào tab CLI (sau `enable`).
4. Gán IP tĩnh các PC theo `configs/PCs.txt`.
5. Kiểm tra: `show vlan brief`, `show interfaces trunk`, `show ip route`, ping T01–T16 trong báo cáo.
6. Failover: trên R1 `interface g0/1` → `shutdown`, xem floating route AD 10, rồi `no shutdown`.

## GitHub

https://github.com/nmquys/ND-Lab03
