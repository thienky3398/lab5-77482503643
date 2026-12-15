# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): FAIL (ket qua sai ngay tu phep nhan dau)
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:  phep nhan thu 1, t=205 ns, p=0 thay vi 0x8f, acc khong cong dung mcand
- Vi sao smoke test khong thay: smoke test cung thay loi (FAIL) nhung chi bao so phep sai, khong chi ra thoi diem hay tin hieu sai
- Dong RTL sai va cach sua:  dong 57 rtl/mul16.sv: "if (b[cnt])" doi thanh "if (mplier[0])"

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..)     | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   |  PASS                          |   FAIL                                   |
| 2   |  PASS                          |   FAIL                                   |
| 3   |  FAIL                          |   FAIL                                   |
| 4   |  FAIL                          |   FAIL                                   |
| 5   |  PASS                          |   FAIL                                   |

+ Smoke test khong thu backpressure vì resp_ready luon bang 1, va khong gui request lien tuc khi bo nhan dang ban.
## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1 
- Tren dang song: thoi diem, tin hieu sai, gia tri: ~1455 ns: state=DONE, resp_valid=1, resp_ready=0 tai canh len, canh sau state ve IDLE va resp_valid ve 0
- Gia thuyet (dong RTL nao sai, vi sao): FSM o trang thai DONE chuyen ve IDLE vo dieu kien, khong kiem tra resp_ready, nen khi resp_ready=0 ket qua bi bo. 
- Xac nhan: diff rtl/mul16.sv rtl_loi/mul16_l1.sv cho thay dong 44 sai: ban loi viet "DONE: state_next = IDLE;" thieu dieu kien "if (resp_ready)". Dung voi gia thuyet: FSM roi DONE khong cho resp_ready.

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2 (va A3: do tre 0 chu ky)
- Tren dang song: ~195-205 ns: state=DONE, resp_valid=1 va req_ready=1 cung luc; req_ready con len 1 o ca DONE va IDLE; acc/p tinh dung 0x8F
- Gia thuyet:dong assign req_ready dieu kien qua rong, bang 1 o ca IDLE va DONE; dac ta chi cho req_ready = 1 o IDLE. Nen o DONE req_ready va resp_valid cung bang 1 (vi pham A2).
- Xac nhan: diff rtl/mul16.sv rtl_loi/mul16_l2.sv cho thay dong 65 sai: ban loi viet "assign req_ready = (state != CALC);", ban dung la "(state == IDLE)". state != CALC dung ca o DONE nen req_ready va resp_valid cung bang 1. Dung voi gia thuyet.

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3, va scoreboard (p thieu a<<15 voi b[15]=1; smoke test sai 93/206)
- Tren dang song: CALC dai 15 chu ky; cnt chi toi E trong CALC, F chi xuat hien khi state da la DONE; acc dung 0x8F voi 13x11 vi b[15]=0
- Gia thuyet: dieu kien roi CALC (cnt so sanh voi W-2 thay vi W-1) lam FSM thoat som 1 chu ky, mat lan lap cuoi cua bit 15
- Xac nhan: diff rtl/mul16.sv rtl_loi/mul16_l3.sv cho thay dong 23 sai: ban loi viet "localparam int LAST = W - 2;", ban dung la "W - 1". FSM coi cnt = W-2 la vong cuoi nen roi CALC som 1 chu ky, mat lan lap cuoi (bit 15). Dung voi gia thuyet.

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x8f, mong doi 0x0
- Kiem tra nao bat duoc: chi scoreboard (khong co A1-A4)
- Tren dang song: phep 0x0 nhan luc ~215 ns: acc giu nguyen 0x8F suot CALC (state=01), p=0x8F o DONE; phep 1x1 sau do: acc=0x8F luc nap, thanh 0x90
- Gia thuyet: nhánh nạp (khi nhận yêu cầu, state = IDLE và req_valid) không gán acc = 0, nên p = giá trị đúng + p của phép trước.
- Xac nhan: diff rtl/mul16.sv rtl_loi/mul16_l4.sv cho thay dong 52 sai: ban dung co "acc <= '0;" trong nhanh nap, ban loi bi xoa dong nay. acc khong duoc dat ve 0 khi nhan yeu cau nen cong don ket qua phep truoc. Dung voi gia thuyet.

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x0 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (va scoreboard: ket qua thu 21 p=0x0)
- Tren dang song: ~3835 ns: state=DONE, resp_valid=1, resp_ready=0, req_valid=1; acc va p ve 0, mplier nap b moi (529A) trong luc dang giu ket qua
- Gia thuyet:nhanh nap cua datapath chay ca khi state = DONE (dieu kien nap khong rang buoc state == IDLE / req_ready), nen xoa acc va ghi de ket 
- Xac nhan: diff rtl/mul16.sv rtl_loi/mul16_l5.sv cho thay dong 51 sai: ban loi viet "if (state != CALC && req_valid) begin", ban dung la "if (state == IDLE && req_valid) begin". state != CALC dung ca o DONE nen khi dang giu ket qua (resp_ready=0) ma req_valid=1, nhanh nap van chay: xoa acc, nap mplier moi, ghi de p. Dung voi gia thuyet. 
Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
