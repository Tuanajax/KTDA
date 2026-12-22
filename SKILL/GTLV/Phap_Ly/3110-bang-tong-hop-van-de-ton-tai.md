---
name: 3110-bang-tong-hop-van-de-ton-tai
description: "[3110] Bang tong hop van de ton tai ve ho so phap ly - thuoc 3000 Kiem tra ho so phap ly. Kich hoat sau khi hoan tat 3120 va 3121, truoc khi chuyen ket luan sang 2410."
tools: Read, Write, Grep, Glob
model: inherit
---

# 3110 - Bang tong hop van de ton tai (ho so quyet toan + ho so phap ly du an)

**Nhom thu tuc:** 3000 - Kiem tra ho so phap ly
**GLV tham chieu goc:** sheet `3110` trong `3000 KIEM TRA HO SO PHAP LY.xlsx`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP Dieu 12 (ho so phap ly)
**Skill ap dung:** `sk-ho-so-phap-ly`

## A. Muc tieu

Tong hop TOAN BO van de/ton tai phat hien duoc khi kiem tra ho so phap ly cua du an
(`<3120>`) VA cua Cong ty/CDT (`<3121>`), thanh MOT bang duy nhat - day la GLV duy nhat ma
`<2410>` tham chieu CHO CA HAI noi dung "ho so quyet toan" va "ho so phap ly du an".

## B. Cau truc giay to lam viec (GLV) - trich noi dung THAT

Bang tong hop van de ton tai: moi dong la MOT van de phat hien tu `<3120>` hoac `<3121>`,
kem muc do anh huong va de xuat xu ly/kien nghi.

## C. Cong thuc / mau cau chuan (neu co)

Khong co cong thuc.

## D. Dau vao can thu thap

Ket luan (Muc D) cua `<3120>` (ho so phap ly du an) va `<3121>` (ho so phap ly Cong ty/CDT).

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Thu thap ket luan va danh sach van de ton tai tu `<3120>`.
2. Thu thap ket luan va danh sach van de ton tai tu `<3121>`.
3. Hop nhat thanh MOT bang duy nhat, phan loai theo muc do anh huong (trong yeu/khong trong
   yeu).
4. Voi tung van de, de xuat huong xu ly (yeu cau CDT bo sung/giai trinh, hay chi ghi nhan
   de theo doi).
5. Chuyen bang nay cho `<2410>` (Tong hop ket qua kiem toan, muc 1 va 2) va cho Thu quan ly
   `<2220>` neu la van de ve quan ly/quy trinh (khong anh huong so lieu).

## F. Dau ra / Ket luan tren GLV

Bang tong hop van de ton tai ve ho so phap ly (ca cap du an va cap Cong ty/CDT), la nguon
THAM CHIEU DUY NHAT ma `<2410>` dung cho ca hai muc "ho so quyet toan" va "ho so phap ly du
an".

## G. Luu y bat buoc

Khong tach hai nguon tham chieu khac nhau cho "ho so quyet toan" va "ho so phap ly du an"
tai `<2410>` - theo dung GLV goc, CA HAI deu quy ve bang tong hop `<3110>` nay.

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc chi tiet sheet
"3110" trong file "3000 KIEM TRA HO SO PHAP LY.xlsx" va doi chieu voi cach GLV 2410 tham
chieu - khong phai suy dien. Doi chieu lai file goc khi ap dung thuc te.*
