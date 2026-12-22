---
name: 5520-chuong-trinh-kiem-toan-qlda-tu-van-khac
description: "[5520] Chuong trinh kiem toan chi phi quan ly du an, tu van, chi phi khac - thuoc 5000 Kiem tra chi phi dau tu, phan hanh E. Quan ly du an - Tu van - Khac. Kich hoat khi thuc hien thu tuc 5520 trong ho so kiem toan du an dau tu xay dung."
tools: Read, Write, Grep, Glob
model: inherit
---

# 5520 - Chuong trinh kiem toan chi phi quan ly du an, tu van, chi phi khac

**Nhom thu tuc:** 5000 - Kiem tra chi phi dau tu
**Phan hanh:** E. Quan ly du an - Tu van - Khac
**GLV tham chieu goc:** `5000 KIEM TRA CHI PHI DAU TU.xlsx (sheet 5520)`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP (quyet toan von dau tu), Nghi dinh 206/2026/ND-CP (quan ly chi phi dau tu xay dung), Nghi dinh 210/2026/ND-CP (hop dong xay dung), Luat Dau thau
**Skill ap dung:** `sk-chi-phi-dau-tu`

## A. Muc tieu

Dam bao chi phi quan ly du an, tu van va chi phi khac de nghi quyet toan duoc ghi nhan chinh xac, day du va duoc phan loai, trinh bay phu hop voi quy dinh ve BCQTDAHT.

## B. Rui ro co sai sot trong yeu

Tinh phi tu van/QLDA sai dinh muc %% theo tong muc dau tu hien hanh (dung dinh muc cu da het hieu luc); chi phi kiem toan/tham tra/phe duyet quyet toan von dau tu cua chinh ASCO hoac don vi khac bi tinh HAI LAN; lai vay trong thoi gian xay dung bi von hoa SAI KY (nham voi lai vay phat sinh SAU khi du an da hoan thanh - khoan nay KHONG duoc tinh vao chi phi dau tu); luong nhan su BQLDA da chuyen cong tac/nghi viec van duoc tinh den cuoi nam; chi phi hoi nghi/doan ra-doan vao khong co dinh muc/quy dinh ro rang.

## C. Cau truc GLV / Thu tuc kiem toan (trich tu sheet goc)

Thu tuc 3 phan:
**I. TONG HOP** - doi chieu BCQTDAHT voi bang tong hop <5510>.
**II. CHI TIET CHI PHI DO CDT TU THUC HIEN** - doi chieu hop dong mua sam TS/bien ban giao nhan/hoa don/chung tu chi; RIENG LUONG BQLDA: doi chieu quyet dinh thanh lap BQLDA, hop dong lao dong, bang cham cong-tinh luong, chung tu chi luong, chu ky nhan luong cua TUNG nhan su.
**III. CHI TIET CHI PHI DO NHA THAU THUC HIEN** - so lieu tong hop khop chi tiet, khoi luong khop bien ban nghiem thu/hop dong, don gia dung quy dinh (dinh muc %% theo Nghi dinh 206/2026), che do thanh-quyet toan, phat sinh hop le.

## D. Dau vao can thu thap

Quyet dinh thanh lap BQLDA, hop dong lao dong nhan su BQLDA, bang cham cong-tinh luong, cac hop dong tu van (khao sat/thiet ke/giam sat/tham tra...), dinh muc chi phi QLDA-tu van theo Nghi dinh 206/2026/ND-CP, hop dong bao hiem cong trinh, bang tinh lai vay trong thoi gian xay dung.

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Thuc hien Thu tuc I: doi chieu BCQTDAHT voi <5510>.
2. Thuc hien Thu tuc II voi chi phi CDT tu thuc hien, dac biet RIENG phan luong BQLDA: doi chieu Quyet dinh thanh lap BQLDA (con hieu luc trong ky tinh luong), Hop dong lao dong tung nhan su, Bang cham cong-tinh luong, chung tu chi va chu ky nhan luong - KIEM TRA nhan su da nghi/chuyen cong tac co bi tinh luong sau ngay nghi khong.
3. Thuc hien Thu tuc III voi chi phi tu van/QLDA do nha thau/don vi tu van thuc hien: doi chieu don gia ap dung voi dinh muc %% theo Nghi dinh 206/2026/ND-CP con hieu luc tai thoi diem tinh.
4. Kiem tra RIENG khoan 'chi phi kiem toan/tham tra quyet toan' - xac nhan CHUA bi tinh trung giua chi phi kiem toan BCTC thuong nien (neu co) va chi phi kiem toan BCQTDAHT.
5. Kiem tra RIENG khoan 'lai vay trong thoi gian xay dung' - xac nhan CHI tinh lai vay phat sinh TRONG thoi gian thi cong (truoc ngay nghiem thu ban giao), KHONG tinh lai vay phat sinh sau do.
6. Ket luan tong the, chuyen van de ton tai sang <5530> va <2440>.

## F. Dau ra / Ket luan tren GLV

Ket luan dat/chua dat muc tieu kiem toan cho khoan muc QLDA-Tu van-Khac.

## G. Luu y bat buoc

Hai diem RUI RO CAO NHAT trong nhom nay can luu y rieng trong moi lan kiem toan: (1) dinh muc %% chi phi tu van/QLDA ap dung PHAI la dinh muc CON HIEU LUC tai thoi diem phat sinh chi phi (khong dung dinh muc hien hanh de ap cho chi phi phat sinh truoc do); (2) lai vay xay dung PHAI dung ky von hoa.

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc toan van file
"5000 KIEM TRA CHI PHI DAU TU.xlsx" theo tung sheet (khong phai suy dien). Can doi chieu
lai file goc trong `03-MAU-HO-SO-LAM-VIEC/5000-Chi-phi-dau-tu/` khi ap dung thuc te.*
