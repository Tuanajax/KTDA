---
name: 5230-phap-ly-goi-thau-xay-dung
description: "[5230] Kiem tra ho so phap ly chi phi xay dung theo goi thau - thuoc 5000 Kiem tra chi phi dau tu, phan hanh B. Chi phi xay dung. Kich hoat khi thuc hien thu tuc 5230 trong ho so kiem toan du an dau tu xay dung."
tools: Read, Write, Grep, Glob
model: inherit
---

# 5230 - Kiem tra ho so phap ly chi phi xay dung theo goi thau

**Nhom thu tuc:** 5000 - Kiem tra chi phi dau tu
**Phan hanh:** B. Chi phi xay dung
**GLV tham chieu goc:** `5000 KIEM TRA CHI PHI DAU TU.xlsx (sheet 5230)`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP (quyet toan von dau tu), Nghi dinh 206/2026/ND-CP (quan ly chi phi dau tu xay dung), Nghi dinh 210/2026/ND-CP (hop dong xay dung), Luat Dau thau
**Skill ap dung:** `sk-chi-phi-dau-tu`

## A. Muc tieu

Dam bao qua trinh lua chon nha thau va thuc hien hop dong cua TUNG GOI THAU xay dung co day du ho so phap ly, dung trinh tu va tham quyen theo Luat Dau thau va Luat Xay dung. GLV nay LAP RIENG cho MOI goi thau (goi thau so 1 dung ban <5230-1>, goi thau so 2 dung <5230-2>...).

## B. Rui ro co sai sot trong yeu

Khoi luong quyet toan vuot ban ve hoan cong/bien ban nghiem thu thuc te; don gia ap sai (khong dung hop dong/dinh muc Nha nuoc/gia thi truong tai thoi diem); chi dinh thau/dau thau khong dung trinh tu Luat Dau thau (chia nho goi thau de chi dinh, danh gia HSDT sai tieu chuan HSMT); khoi luong phat sinh khong co van ban phe duyet truoc khi thi cong; ap dung sai nguyen tac loai hop dong (tron goi ma quyet toan theo khoi luong do boc).

## C. Cau truc GLV / Thu tuc kiem toan (trich tu sheet goc)

5 nhom ho so can kiem tra cho tung goi thau:
**(A) Ho so chung hang muc** - ban ve thiet ke, du toan chi tiet, tham tra thiet ke/du toan, phe duyet thiet ke KT/BVTC, phe duyet du toan.
**(B) Dau thau-chi dinh thau** - tham dinh + duyet Ke hoach lua chon nha thau (KHLCNT), Ho so moi thau/yeu cau (HSMT/HSYC), quyet dinh to chuyen gia, toan bo qua trinh dau thau (dang tai, so tuyen, moi thau, du thau, mo thau, danh gia xep hang, trinh/tham dinh/phe duyet ket qua).
**(C) Hop dong** - bien ban thuong thao, hop dong xay dung (gia/hinh thuc/thoi gian/dieu khoan phat sinh-phat), van ban phe duyet hop dong.
**(D) Tai lieu qua trinh thuc hien** - nhat ky thi cong dong dau giap lai, chung chi hanh nghe giam sat, ho so chat luong vat tu/thiet bi, cac bien ban nghiem thu tung cong doan, bien ban do dac/quan trac lun (neu co), chung chi su phu hop.
**(E) Ket thuc cong trinh** - bao cao chat luong cua cac ben, ban ve hoan cong, bien ban thoa thuan tien do A-B, bien ban nghiem thu khoi luong hoan thanh, quyet toan A-B.

## D. Dau vao can thu thap

Du toan/thiet ke duoc duyet, ho so dau thau/chi dinh thau, hop dong xay dung va phu luc, nhat ky thi cong, bien ban nghiem thu tung cong doan va nghiem thu khoi luong hoan thanh, ban ve hoan cong, quyet toan A-B tung goi thau.

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Xac dinh hinh thuc lua chon nha thau da ap dung cho goi thau (dau thau rong rai/han che/chi dinh thau/tu thuc hien) va KIEM TRA DIEU KIEN cho phep ap dung hinh thuc do.
2. Doi chieu nhom (A): thiet ke-du toan duoc duyet DUNG THAM QUYEN cap quyet dinh.
3. Doi chieu nhom (B): toan bo trinh tu dau thau/chi dinh thau DAY DU, dung thoi han, dung mau bieu theo Luat Dau thau.
4. Doi chieu nhom (C): gia/dieu kien hop dong khop voi Quyet dinh phe duyet ket qua lua chon nha thau va Bien ban thuong thao.
5. Doi chieu nhom (D): nhat ky thi cong lien tuc, khong co khoang trong bat thuong; chung chi hanh nghe giam sat con hieu luc.
6. Doi chieu nhom (E): ban ve hoan cong khop voi thuc te thi cong, co day du bien ban nghiem thu truoc khi quyet toan A-B.
7. Ket luan tinh day du/hop le ho so phap ly cua goi thau, chuyen van de (neu co) sang <5240> va <2440>.

## F. Dau ra / Ket luan tren GLV

Ket luan ve tinh hop le ho so phap ly cua TUNG goi thau xay dung, la dieu kien tien quyet de GLV <5240> thuc hien kiem tra chi tiet so lieu.

## G. Luu y bat buoc

Day la mau DUNG CHUNG cho moi goi thau (ky hieu '-n' ung voi so thu tu goi thau) - nen dung lai cau truc GLV <3130> (checklist ho so phap ly du an) khi ap dung cho tung goi thau cu the, vi ban chat la cung mot checklist.

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc toan van file
"5000 KIEM TRA CHI PHI DAU TU.xlsx" theo tung sheet (khong phai suy dien). Can doi chieu
lai file goc trong `03-MAU-HO-SO-LAM-VIEC/5000-Chi-phi-dau-tu/` khi ap dung thuc te.*
