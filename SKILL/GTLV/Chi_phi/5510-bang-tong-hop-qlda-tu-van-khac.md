---
name: 5510-bang-tong-hop-qlda-tu-van-khac
description: "[5510] Bang tong hop chi phi quan ly du an, tu van, chi phi khac - thuoc 5000 Kiem tra chi phi dau tu, phan hanh E. Quan ly du an - Tu van - Khac. Kich hoat khi thuc hien thu tuc 5510 trong ho so kiem toan du an dau tu xay dung."
tools: Read, Write, Grep, Glob
model: inherit
---

# 5510 - Bang tong hop chi phi quan ly du an, tu van, chi phi khac

**Nhom thu tuc:** 5000 - Kiem tra chi phi dau tu
**Phan hanh:** E. Quan ly du an - Tu van - Khac
**GLV tham chieu goc:** `5000 KIEM TRA CHI PHI DAU TU.xlsx (sheet 5510)`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP (quyet toan von dau tu), Nghi dinh 206/2026/ND-CP (quan ly chi phi dau tu xay dung), Nghi dinh 210/2026/ND-CP (hop dong xay dung), Luat Dau thau
**Skill ap dung:** `sk-chi-phi-dau-tu`

## A. Muc tieu

Tong hop toan bo chi phi quan ly du an (QLDA), chi phi tu van va chi phi khac de nghi quyet toan, phan theo 3 nhom lon: A. Quan ly du an, B. Tu van, C. Chi khac.

## B. Rui ro co sai sot trong yeu

Tinh phi tu van/QLDA sai dinh muc %% theo tong muc dau tu hien hanh (dung dinh muc cu da het hieu luc); chi phi kiem toan/tham tra/phe duyet quyet toan von dau tu cua chinh ASCO hoac don vi khac bi tinh HAI LAN; lai vay trong thoi gian xay dung bi von hoa SAI KY (nham voi lai vay phat sinh SAU khi du an da hoan thanh - khoan nay KHONG duoc tinh vao chi phi dau tu); luong nhan su BQLDA da chuyen cong tac/nghi viec van duoc tinh den cuoi nam; chi phi hoi nghi/doan ra-doan vao khong co dinh muc/quy dinh ro rang.

## C. Cau truc GLV / Thu tuc kiem toan (trich tu sheet goc)

Bang tong hop 3 nhom:
**A. QUAN LY DU AN** - I. Do nha thau thuc hien (13 khoan theo Nghi dinh quan ly chi phi: lap BC dau tu/du an, to chuc GPMB, thi tuyen kien truc, tham dinh du an, tham dinh thiet ke-du toan, lua chon nha thau, quan ly chat luong/khoi luong/tien do/chi phi, an toan-ve sinh moi truong, lap dinh muc-don gia, kiem tra chat luong vat lieu, kiem tra chung nhan an toan chiu luc, nghiem thu-thanh toan-quyet toan hop dong, nghiem thu ban giao); II. Do CDT tu thuc hien (luong, phu cap, BHXH/BHYT/BHTN/KPCD, thuong, phuc loi, lam them gio, cong tac phi, vat tu van phong, dich vu cong cong, mua sam TS quan ly, sua chua TS, thue muon, hoi nghi, doan ra/vao, du phong).
**B. TU VAN** - 20 khoan: khao sat, lap du an, tham tra hieu qua, thi tuyen kien truc, thiet ke, tham tra thiet ke/du toan, lap HSMT/danh gia HS, giam sat khao sat/thi cong/lap dat, danh gia tac dong moi truong, lap dinh muc-don gia, kiem soat chi phi, quan ly chi phi, tu van QLDA, thi nghiem chuyen nganh, kiem tra chat luong, kiem tra chung nhan an toan, giam sat-danh gia du an, quy doi chi phi ve thoi diem ban giao, tu van khac.
**C. CHI KHAC** - 10 khoan: ra pha bom min, bao hiem cong trinh, di chuyen thiet bi/lao dong, dang kiem/quan trac bien dang, an toan giao thong thi cong, hoan tra ha tang ky thuat, **chi phi kiem toan/tham tra/phe duyet quyet toan von dau tu**, nghien cuu KHCN/von luu dong ban dau/**lai vay trong thoi gian xay dung**/chay thu, phi-le phi, khoan khac.

## D. Dau vao can thu thap

Quyet dinh thanh lap BQLDA, hop dong lao dong nhan su BQLDA, bang cham cong-tinh luong, cac hop dong tu van (khao sat/thiet ke/giam sat/tham tra...), dinh muc chi phi QLDA-tu van theo Nghi dinh 206/2026/ND-CP, hop dong bao hiem cong trinh, bang tinh lai vay trong thoi gian xay dung.

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Liet ke toan bo khoan chi theo 3 nhom A/B/C noi tren, khong bo sot khoan nao trong 13+20+10 muc chi tiet.
2. Dien gia tri Du toan duyet/BCQT cho tung khoan, tinh Chenh lech.
3. Danh dau rieng khoan 'Chi phi kiem toan/tham tra quyet toan' va 'Lai vay trong thoi gian xay dung' de kiem tra ky hon o <5520>/<5530> (2 khoan de sai sot nhat).
4. Chuyen sang <5520> de kiem tra chi tiet.

## F. Dau ra / Ket luan tren GLV

Bang tong hop 3 nhom A/B/C hoan chinh, dau vao cho chuong trinh kiem toan <5520>.

## G. Luu y bat buoc

Day la nhom co SO LUONG KHOAN MUC NHIEU NHAT (43 khoan nho) trong toan bo 5000 - de bo sot khi tong hop, nen doi chieu tung khoan voi danh muc goc truoc khi ket luan.

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc toan van file
"5000 KIEM TRA CHI PHI DAU TU.xlsx" theo tung sheet (khong phai suy dien). Can doi chieu
lai file goc trong `03-MAU-HO-SO-LAM-VIEC/5000-Chi-phi-dau-tu/` khi ap dung thuc te.*
