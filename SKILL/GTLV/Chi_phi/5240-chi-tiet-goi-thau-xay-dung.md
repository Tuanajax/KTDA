---
name: 5240-chi-tiet-goi-thau-xay-dung
description: "[5240] Giay to lam viec chi tiet chi phi xay dung theo goi thau - thuoc 5000 Kiem tra chi phi dau tu, phan hanh B. Chi phi xay dung. Kich hoat khi thuc hien thu tuc 5240 trong ho so kiem toan du an dau tu xay dung."
tools: Read, Write, Grep, Glob
model: inherit
---

# 5240 - Giay to lam viec chi tiet chi phi xay dung theo goi thau

**Nhom thu tuc:** 5000 - Kiem tra chi phi dau tu
**Phan hanh:** B. Chi phi xay dung
**GLV tham chieu goc:** `5000 KIEM TRA CHI PHI DAU TU.xlsx (sheet 5240)`
**Can cu chuan muc/van ban:** Nghi dinh 193/2026/ND-CP (quyet toan von dau tu), Nghi dinh 206/2026/ND-CP (quan ly chi phi dau tu xay dung), Nghi dinh 210/2026/ND-CP (hop dong xay dung), Luat Dau thau
**Skill ap dung:** `sk-chi-phi-dau-tu`

## A. Muc tieu

Kiem tra chi tiet khoi luong, don gia cua TUNG goi thau xay dung (lap rieng ban <5240-n> cho moi goi thau), doi chieu voi ho so hoan cong va nghiem thu thuc te.

## B. Rui ro co sai sot trong yeu

Khoi luong quyet toan vuot ban ve hoan cong/bien ban nghiem thu thuc te; don gia ap sai (khong dung hop dong/dinh muc Nha nuoc/gia thi truong tai thoi diem); chi dinh thau/dau thau khong dung trinh tu Luat Dau thau (chia nho goi thau de chi dinh, danh gia HSDT sai tieu chuan HSMT); khoi luong phat sinh khong co van ban phe duyet truoc khi thi cong; ap dung sai nguyen tac loai hop dong (tron goi ma quyet toan theo khoi luong do boc).

## C. Cau truc GLV / Thu tuc kiem toan (trich tu sheet goc)

5 tieu chi doi chieu cho tung hang muc cong viec: {a} Khoi luong theo ban ve hoan cong, {b} Khoi luong theo bien ban nghiem thu tong hop, {c} Chung loai/xuat xu vat lieu so voi hop dong, {d} Don gia hop dong/don gia bo sung (phat sinh), {e} Don gia hoa don (doi voi vat lieu chinh). Cot gia tri tach rieng Vat lieu / Nhan cong / May thi cong. Co the dung cong cu tinh toan di kem: DGTH (chenh lech khoi luong & don gia tong hop), DGCT (chenh lech don gia chi tiet theo cau truc A-vat lieu/B-nhan cong/C-may/D-truc tiep phi/F-chi phi chung/H-thu nhap chiu thue tinh truoc/L-thue GTGT/N-nha tam), KLCT1 (chenh lech khoi luong theo don gia XDCB + don gia thuc te), Bu1 (chenh lech bu gia vat tu).

## D. Dau vao can thu thap

Du toan/thiet ke duoc duyet, ho so dau thau/chi dinh thau, hop dong xay dung va phu luc, nhat ky thi cong, bien ban nghiem thu tung cong doan va nghiem thu khoi luong hoan thanh, ban ve hoan cong, quyet toan A-B tung goi thau.

## E. Thu tuc thuc hien (Agent lam theo thu tu)

1. Lay danh sach hang muc/khoi luong quyet toan can kiem tra chi tiet cua goi thau (theo co mau da tinh tai <1730>, hoac kiem tra 100% neu gia tri goi thau nho).
2. Doi chieu {a} khoi luong ban ve hoan cong voi {b} bien ban nghiem thu tong hop - PHAI KHOP, neu lech phai co giai trinh.
3. Doi chieu {c} chung loai/xuat xu vat lieu thuc te voi quy dinh trong hop dong.
4. Doi chieu {d} don gia ap dung (hop dong goc hoac don gia bo sung da duoc phe duyet) voi {e} don gia theo hoa don dau vao (kiem tra tinh hop ly, khong bat buoc khop tuyet doi neu hop dong la tron goi/don gia co dinh).
5. Dung DGTH/DGCT/KLCT1/Bu1 (neu can) de tinh chenh lech cu the khi phat hien sai khac khoi luong hoac don gia.
6. Ket luan tung hang muc: phu hop/chua phu hop, tong hop chenh lech chuyen vao <5210>/<2410>.

## F. Dau ra / Ket luan tren GLV

Bang chi tiet chenh lech khoi luong/don gia theo tung hang muc cua goi thau, chuyen tong hop vao <5210> va <2410>.

## G. Luu y bat buoc

Doi voi hop dong TRON GOI, KHONG duoc yeu cau doi chieu don gia chi tiet tru khi co phat sinh ngoai pham vi hop dong goc duoc phe duyet - kiem tra SAI LOAI HOP DONG se dan den ket luan sai.

---
*Noi dung duoc dung lai tu phat hien thuc cua agent nghien cuu khi doc toan van file
"5000 KIEM TRA CHI PHI DAU TU.xlsx" theo tung sheet (khong phai suy dien). Can doi chieu
lai file goc trong `03-MAU-HO-SO-LAM-VIEC/5000-Chi-phi-dau-tu/` khi ap dung thuc te.*
