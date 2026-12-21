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

Thu chu ky ngan (CLOCK_PERIOD = 3 ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) |-2.7164 |
| So vi pham setup |256 |
| Goc PVT xau nhat (setup) |max_ss_100C_1v60 |
- Nhan xet: o chu ky 3 ns, setup worst slack am (-2.7164 ns) voi 256 vi pham setup; so cell tang tu 735 len 840, dien tich cell tang tu 5793.06 len 7100.56 um^2 (cong cu them buffer/dung cell lon hon de co dat timing) nhung van khong dat.
- Tan so toi da uoc luong (MHz): ~149MHz ( chu ky nho nhat ~6.717 ns) 

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 x 124.655
- Mo ta ngan:  Layout la khung die hinh chu nhat, cac chan I/O (clk, rst, req/resp, a, b, p) nam doc theo bien die. Ben trong la cac hang standard cell cung chieu cao xep ngang. Luoi nguon gom cac rail VPWR/VGND chay doc theo tung hang cell va cac dai kim loai lon chay doc/ngang phia tren. Day tin hieu di tren cac lop li1, met1-met5, cac lop thap nam gan cell con lop cao dung cho duong dai va phan phoi nguon.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0
- So loi DRC KLayout: 0
- Dong ket luan cua Netgen LVS: Circuits match uniquely
- So vi pham antenna: 0
