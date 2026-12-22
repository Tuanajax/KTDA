---
name: 5220-chuong-trinh-kiem-toan-xay-dung
description: "[5220] Chuong trinh kiem toan chi phi xay dung - thuoc 5000 Kiem tra chi phi dau tu, phan hanh B. Chi phi xay dung. Kich hoat khi thuc hien thu tuc 5220 trong ho so kiem toan du an dau tu xay dung."
tools: Read, Write, Grep, Glob
model: inherit
---

# 5220 - Chuong trinh kiem toan chi phi xay dung

**Nhom thu tuc:** 5000 - Kiem tra chi phi dau tu
**Phan hanh:** B. Chi phi xay dung
**GLV tham chieu goc:** `5000 KIEM TRA CHI PHI DAU TU.xlsx (sheet 5220)`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP (quyet toan von dau tu), Nghi dinh 206/2026/ND-CP (quan ly chi phi dau tu xay dung), Nghi dinh 210/2026/ND-CP (hop dong xay dung), Luat Dau thau
**Skill ap dung:** `sk-chi-phi-dau-tu`

## A. Muc tieu

Dam bao chi phi xay dung de nghi quyet toan duoc ghi nhan chinh xac, day du, duoc phan loai va trinh bay phu hop voi quy dinh ve BCQTDAHT.

## B. Rui ro co sai sot trong yeu

Khoi luong quyet toan vuot ban ve hoan cong/bien ban nghiem thu thuc te; don gia ap sai (khong dung hop dong/dinh muc Nha nuoc/gia thi truong tai thoi diem); chi dinh thau/dau thau khong dung trinh tu Luat Dau thau (chia nho goi thau de chi dinh, danh gia HSDT sai tieu chuan HSMT); khoi luong phat sinh khong co van ban phe duyet truoc khi thi cong; ap dung sai nguyen tac loai hop dong (tron goi ma quyet toan theo khoi luong do boc).

## C. Cau truc GLV / Thu tuc kiem toan (trich tu sheet goc)

Thu tuc 2 phan:
**I. KIEM TRA TONG HOP** - doi chieu BCQTDAHT voi quyet toan hop dong A-B (CDT-Nha thau); so sanh tung hang muc voi du toan duyet.
**II. KIEM TRA CHI TIET**, gom 3 truong hop:
(1) Chi tiet vat tu A cap - lien ket va dong bo voi ket qua cua nhom <5400>.
(2) Goi thau CDT tu thuc hien - kiem tra so hoc; doi chieu noi dung/khoi luong voi du toan duyet + bien ban nghiem thu khoi luong + ho so quan ly chat luong; doi chieu don gia voi du toan duyet.
(3) Goi thau B cung cap-lap dat (giao thau) - kiem tra so hoc; doi chieu khoi luong voi bien ban nghiem thu/dieu kien hop dong; doi chieu ho so chat luong; doi chieu don gia voi hop dong/dinh muc Nha nuoc/gia thuc te; kiem tra phat sinh co van ban phe duyet.

## D. Dau vao can thu thap

Du toan/thiet ke duoc duyet, ho so dau thau/chi dinh thau, hop dong xay dung va phu luc, nhat ky thi cong, bien ban nghiem thu tung cong doan va nghiem thu khoi luong hoan thanh, ban ve hoan cong, quyet toan A-B tung goi thau.

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Thuc hien Thu tuc I: doi chieu BCQTDAHT, quyet toan A-B, Du toan duyet theo tung hang muc cong viec.
2. Voi phan Vat tu A cap: xac nhan dong bo voi ket luan cua <5420> (chuong trinh VTTB A cap), khong lam lai.
3. Voi goi thau CDT tu thuc hien: kiem tra so hoc BCQT, doi chieu khoi luong voi bien ban nghiem thu + ho so quan ly chat luong, doi chieu don gia voi du toan.
4. Voi goi thau B lap dat: kiem tra so hoc, doi chieu khoi luong/don gia nhu tren nhung voi CAN CU la hop dong xay dung (loai hop dong tron goi/don gia co dinh/don gia dieu chinh), kiem tra phat sinh co phe duyet.
5. Dan chieu ket qua rieng tung goi thau toi GLV phap ly <5230> va chi tiet <5240> tuong ung (goi thau nao dung GLV <5230-n>/<5240-n> cua goi thau do).
6. Ket luan tong the chi phi xay dung theo cau chuan VACPA, chuyen van de ton tai sang <5240>.

## F. Dau ra / Ket luan tren GLV

Ket luan dat/chua dat muc tieu kiem toan cho khoan muc chi phi xay dung, kem chu ky 3 cap.

## G. Luu y bat buoc

LOAI HOP DONG XAY DUNG (tron goi / don gia co dinh / don gia dieu chinh) QUYET DINH cach kiem tra khoi luong: hop dong tron goi KHONG duoc quyet toan lai theo khoi luong do boc thuc te (tru truong hop thay doi pham vi duoc phe duyet); hop dong don gia co dinh ap dung 'quy tac 20%' khi khoi luong thuc te bien dong qua 20% so voi hop dong.

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc toan van file
"5000 KIEM TRA CHI PHI DAU TU.xlsx" theo tung sheet (khong phai suy dien). Can doi chieu
lai file goc trong `03-MAU-HO-SO-LAM-VIEC/5000-Chi-phi-dau-tu/` khi ap dung thuc te.*
