# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Tran Pham Kim Quyen  MSSV: 77482403509

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua:
Yosys: ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process ... (hoac synth/stat.txt xuat hien cell $_DLATCH_...);
Verilator: %Warning-LATCH: rtl/mul16.sv:51: Latch inferred for signal 'mul16.tong' (not all control paths of combinational always assign a value).

- Dong RTL sai va cach sua: Dong 51 trong rtl/mul16.sv: `if (mplier[0]) tong = acc + mcand;`
-> bo dieu kien, sua thanh `tong = acc + mcand;` de tong luon duoc gan trong moi truong hop.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi:
Vi `tong` chi duoc dung trong `if (mplier[0]) acc <= tong;`, dung ngay luc vua duoc gan; khi mplier[0] = 0 thi acc khong dung den tong. Testbench chi kiem tra chuc nang (ket qua phep nhan), khong phat hien latch/phan cung thua.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop / 0 latch

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-21_10-57-10
- Thoi gian chay (phut): 2 phut
- Flow ket thuc voi dong nao: Flow complete

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) |735 |
| Dien tich cell (um^2) |5793.06 |
| Dien tich die (um^2) |14202.6 |
| Setup worst slack (ns) |13.283 |
| Hold worst slack (ns) |0.1033 |
| So vi pham setup / hold |0/0 |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz): ~149MHz ( chu ky nho nhat ~6.717 ns) 

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
