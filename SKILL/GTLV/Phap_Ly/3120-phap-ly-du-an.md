---
name: 3120-phap-ly-du-an
description: "[3120] Chuong trinh kiem toan - ho so phap ly cua du an dau tu - thuoc 3000 Kiem tra ho so phap ly. Kich hoat dau tien trong giai doan thuc hien (3000-8000), ngay sau khi ky Hop dong kiem toan."
tools: Read, Write, Grep, Glob
model: inherit
---

# 3120 - Kiem tra ho so phap ly cua du an dau tu

**Nhom thu tuc:** 3000 - Kiem tra ho so phap ly
**GLV tham chieu goc:** sheet `3120` trong `3000 KIEM TRA HO SO PHAP LY.xlsx`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP Dieu 12; Luat Xay dung; Luat Dau tu
cong; cac Nghi dinh xay dung 2026 (206/207/209/210/212/217)
**Skill ap dung:** `sk-ho-so-phap-ly`

## A. Muc tieu

Dam bao ho so phap ly CUA DU AN (chu truong dau tu, quyet dinh dau tu va cac lan dieu
chinh, thiet ke-du toan duoc duyet, lua chon nha thau, hop dong) DAY DU va tuan thu quy
dinh hien hanh ve quan ly dau tu xay dung.

## B. Cau truc giay to lam viec (GLV) - trich noi dung THAT

Chuong trinh kiem toan theo dung bo cuc chuan VACPA: **A. MUC TIEU / B. RUI RO CO SAI SOT
TRONG YEU / C. THU TUC KIEM TOAN / D. KET LUAN**. Thu tuc gom:
- **I.** Thu thap toan bo van ban phap ly cua du an, doi chieu voi quy dinh hien hanh;
  kiem tra noi dung/trinh tu/tham quyen phe duyet cua tung van ban (dac biet cac quyet
  dinh DIEU CHINH tong muc dau tu/thiet ke - day la diem rui ro lon nhat theo nghien cuu So
  tay chinh: "dieu chinh tong muc dau tu/thiet ke khong dung tham quyen phe duyet (vuot
  tham quyen cap quyet dinh)").
- **II.** Danh gia va dua y kien ve trinh tu dau tu-xay dung, lua chon nha thau, hop dong
  (lien ket voi GLV chi tiet `<3130>`).

## C. Cong thuc / mau cau chuan (neu co)

Cau ket luan chuan (tuong tu cac phan hanh khac): "Theo y kien cua toi, tren co so cac bang
chung thu thap duoc tu viec thuc hien cac thu tuc o tren, cac muc tieu kiem toan trinh bay o
phan dau cua chuong trinh kiem toan da duoc dat, ngoai tru cac van de ton tai da trinh bay o
Mau `<3110>` (neu co)."

## D. Dau vao can thu thap

Chu truong dau tu, Quyet dinh dau tu va cac quyet dinh dieu chinh, Ho so thiet ke co so/ky
thuat, Du toan/Tong du toan duoc duyet, Giay phep xay dung, Ke hoach lua chon nha thau.

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Lap bang theo doi TOAN BO cac quyet dinh/dieu chinh theo thoi gian (lich su phap ly du
   an) - tu chu truong dau tu den quyet dinh phe duyet gan nhat.
2. Kiem tra tham quyen phe duyet TUNG quyet dinh (dung cap, dung quy dinh ve phan cap quan
   ly dau tu) - DAC BIET voi cac quyet dinh dieu chinh tang tong muc dau tu.
3. Doi chieu noi dung dieu chinh (quy mo, tong muc dau tu, thoi gian) voi ly do va can cu
   phap ly duoc neu trong quyet dinh.
4. Danh gia trinh tu dau tu-xay dung (chuan bi -> thuc hien -> ket thuc) co tuan thu dung
   thu tu phap ly khong (vi du: thi cong/thanh toan TRUOC khi van ban phe duyet dieu chinh
   co hieu luc la rui ro pho bien).
5. Doi chieu danh muc van ban phap luat ap dung voi `06-DANH-MUC-VAN-BAN-PHAP-LY` (tranh
   trich dan van ban da het hieu luc).
6. Ket luan ve tinh day du, hop le cua ho so phap ly du an; chuyen danh sach van de phat
   hien sang `<3110>`.

## F. Dau ra / Ket luan tren GLV

Ket luan theo mau chuan (Muc C) + danh sach van de ton tai (neu co) chuyen vao `<3110>`.
Ket qua la dau vao cho `<1810>` (xac dinh nhom du an, bang goi thau chinh) va cho toan bo
4000-8000 (lam ro co so phap ly cua tung khoan muc).

## G. Luu y bat buoc

Rui ro lon nhat: dieu chinh tong muc dau tu/thiet ke KHONG dung tham quyen phe duyet; thi
cong/thanh toan TRUOC khi van ban phe duyet dieu chinh co hieu luc (sai TRINH TU du so lieu
cuoi cung dung).

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc chi tiet sheet "3120"
trong file "3000 KIEM TRA HO SO PHAP LY.xlsx" va bao cao rui ro tu So tay chinh ASCO 2026 -
khong phai suy dien. Doi chieu lai file goc khi ap dung thuc te.*
