---
title: Sun-Temple
date: 2026-03-25
event: TAMUctf 2026
tags: reverse
---

# Sun-Temple

## Đề bài
Đề bài cho ta 1 file như sau: [sun-temple](files/sun-temple/sun-temple)
## Phân tích
Sử dụng các lệnh **file** và **strings** để tìm hiểu các thuộc tính, ta thu được:

![image](images/sun-temple/3b368ce8-acc6-4b24-af64-a877e5018748.png)

![image](images/sun-temple/35a7724a-3308-4bfb-aa63-ef0fd565bab7.png)

Ta thấy đây là 1 file ELF x86-64 quen thuộc, do đó có thể sử dụng Ghidra để dịch ngược, tuy nhiên do nó đã bị stripped nên các tên hàm và tên biến đã bị xóa hết. Ngoài ra từ lệnh **strings** ta thấy file này sẽ hoạt động theo kiểu nhập input vào và check, nếu thỏa mãn các điều kiện của chương trình thì sẽ in ra nội dung file flag.txt

Sử dụng Ghidra dịch ngược file, ta thu được hàm logic chính của chương trình: [FUN_001011c0.c](files/sun-temple/FUN_001011c0.c)
Dễ thấy hàm này đã bị làm rối mã (Obfuscation) sử dụng vòng while cùng các lệnh if-else và biến iStack_354 để điều khiển luồng logic, nhưng do có ít khối lệnh if-else nên ta vẫn có thể trace luồng được. Cụ thể logic hàm này như sau:

1. Biến acStack_318 nhận input của ta và được truyền vào hàm PTR_FUN_00106058() (thực chất đây chính là hàm [FUN_00101640.c](files/sun-temple/FUN_00101640.c)). Biến iVar1 nhận giá trị trả về của hàm này và so sánh với 0, nếu bằng thì iStack_354 sẽ nhận giá trị mà sau đó dẫn đến kết thúc chương trình luôn, vì thế suy ra iVar1 phải khác 0
2. Sau khi thỏa mãn điều kiện iVar1 khác 0, chương trình chạy đến khối lệnh if-else có thực hiện hàm PTR_FUN_00106060() với tham số truyền vào là biến auStack_335 (biến này cũng là tham số thứ 2 của hàm PTR_FUN_00106058() trên). Thực chất PTR_FUN_00106060() chính là hàm [FUN_001020f0.c](files/sun-temple/FUN_001020f0.c). Giá trị trả về của hàm này được gán cho biến uVar4, sau đó chạy vào lệnh kiểm tra điều kiện if(0x341c6e < uVar4), nếu đúng thì iStack_354 lại nhận 1 giá trị dẫn đến kết thúc chương trình, có nghĩa là ta cần uVar4 <= 0x341c6e
3. Khi 2 điều kiện trên thỏa mãn, chương trình sẽ chạy đến khối lệnh mở file flag.txt và in nội dung ra màn hình

Tóm lại ta hiểu được rằng input ta nhập vào sẽ đi qua chuỗi liên tiếp 2 hàm [FUN_00101640.c](files/sun-temple/FUN_00101640.c), [FUN_001020f0.c](files/sun-temple/FUN_001020f0.c) và phải thỏa mãn 2 điều kiện iVar1 khác 0, uVar4 <= 0x341c6e

### Bây giờ ta sẽ phân tích logic hàm FUN_00101640.c:

[FUN_00101640.c](files/sun-temple/FUN_00101640.c)

Hàm này nhận 2 đầu vào param1 và param2 và ta đã biết param1 chính là chuỗi ta nhập vào. Ở ngay đầu chương trình có lệnh 
```C
sVar2 = strlen(param_1);
```
Biến sVar2 lấy độ dài chuỗi input, sau đó đến State 0x2ac870a0:
```C
if (iStack_d4 != 0x2ac870a0) break;
  iStack_c0 = 1;
  uStack_98 = 0;
  uStack_c4 = 0;
  iStack_d4 = 0x7685ffbe;
  if (sVar2 != 0 && (sVar2 & 1) == 0) {
      iStack_d4 = 0x353895ac;
}
```
Nó kiếm tra ta ko nhập vào chuỗi rỗng và chuỗi phải có độ dài chẵn mới cho đi tiếp. Tiếp theo là 3 lệnh cấp phát bộ nhớ:
```C
memset(acStack_38,0,0x10);
memset(acStack_88,0,0x10);
memset(abStack_78,0,0x10);
```
Chương trình tạo ra 3 mảng với kích thước 0x10 (16 bytes) và khởi tạo toàn bộ bằng 0. Lần theo State Machine, ta tìm thấy nơi input bắt đầu được đọc tại State 0x4f3a6851:
```C
if (iStack_d4 != 0x4f3a6851) break;
bStack_cc = (*(code *)PTR_FUN_00106068)(param_1[uStack_b0]);
bStack_c6 = (*(code *)PTR_FUN_00106068)(param_1[uStack_b0 + 1]);
uStack_c4 = 0;
iStack_d4 = 0x7685ffbe;
if (bStack_cc != 0xff && bStack_c6 != 0xff) {
    iStack_d4 = 0x61400159;
}
```
Ở đây, chương trình không đọc cả chuỗi mà đọc từng cặp 2 ký tự (param_1[uStack_b0] và [uStack_b0 + 1]). Hai ký tự này được đẩy qua hàm PTR_FUN_00106068 và lưu kết quả vào 2 biến là bStack_cc và bStack_c6. Nếu cả 2 hợp lệ (khác 0xff), luồng thực thi chuyển sang State 0x61400159. Theo dõi State 0x61400159, ta phát hiện mục đích của mảng 16 bytes acStack_38 được khởi tạo lúc đầu:
```C
if (iStack_d4 != 0x61400159) break;
pcStack_50 = acStack_38 + bStack_cc;
bStack_d5 = bStack_d7;
bStack_d6 = bStack_cd;
iStack_d4 = 0x9e4f8b0;
if (acStack_38[bStack_cc] == '\0') {
    iStack_d4 = 0x3e2be881;
}
```
Chương trình dùng chính giá trị bStack_cc (ký tự thứ nhất của cặp) làm index để tra cứu vào mảng acStack_38. Nó kiểm tra xem ô nhớ này có bằng '\0' hay không. Nếu trống, nó mới cho đi tiếp sang State 0x3e2be881. Tương tự ở State 0x3e2be881, nó làm điều y hệt với ký tự thứ hai của cặp (bStack_c6) và mảng acStack_88:
```C
if (iStack_d4 != 0x3e2be881) break;
uStack_58 = (ulong)bStack_c6;
pcStack_60 = acStack_88 + uStack_58;
bStack_d5 = bStack_d7;
bStack_d6 = bStack_cd;
iStack_d4 = 0x9e4f8b0;
if (acStack_88[uStack_58] == '\0') {
    iStack_d4 = 0x10e103d7;
}
```
Vậy chuyện gì xảy ra nếu cả 2 ký tự đều lọt qua được cửa kiểm tra này? Ta nhảy tới State 0x10e103d7:
```C
if (iStack_d4 != 0x10e103d7) break;
bStack_d5 = bStack_d7;
bStack_d6 = bStack_d7;
iStack_d4 = 0x9e4f8b0;
if (bStack_d7 < 0xc) {
    iStack_d4 = 0x4f7e2b3;
}
```
Ở đây xuất hiện một biến đếm bStack_d7. Nó kiểm tra bStack_d7 < 0xc (nhỏ hơn 12). Nếu đúng, nó vào State chốt hạ 0x4f7e2b3:
```C
while (iStack_d4 == 0x4f7e2b3) {
    *pcStack_50 = '\x01';
    *pcStack_60 = '\x01';
    abStack_78[uStack_58] = bStack_cc;
    bStack_d6 = bStack_d7 + 1;
    *pbStack_48 = bStack_d6;
    iStack_d4 = 0x9e4f8b0;
    bStack_d5 = bStack_d6;
}
```
Khối lệnh này giải thích toàn bộ logic của hàm:
1. Gán '\x01' vào ô nhớ trỏ bởi pcStack_50 và pcStack_60. Đây chính là hành động đánh dấu đã sử dụng. Nếu lần lặp sau nhập lại một ký tự giống hệt, giá trị tra cứu sẽ là 1 chứ không phải '\0', dẫn đến việc văng lỗi.
2. Lưu trữ ký tự thứ nhất bStack_cc vào mảng kết quả abStack_78 tại đúng vị trí do ký tự thứ hai uStack_58 chỉ định.
3. Tăng biến đếm vòng lặp bStack_d7 lên 1.

Chỉ còn lại một điều ta chưa rõ, đó là logic của hàm PTR_FUN_00106068() - thực chất đây chính là hàm [FUN_00103e00.c](files/sun-temple/FUN_00103e00.c). Sử dụng AI phân tích nốt hàm này, ta biết rằng đây là hàm kiểm tra các kí tự nhập vào có phải kí tự Hex hay không, nói cách khác, các kí tự trong input phải từ 0-9, a-f, A-F. Sau đó nó đổi các kí tự sang các số tương ứng từ 0 đến 15

Kết luận:
1. Input hợp lệ phải là chuỗi Hex, độ dài chẵn, tối đa 24 ký tự (vì biến đếm giới hạn ở 0xc tức 12 cặp).
2. Output là một mảng các số nguyên (Byte Array) dài 32 bytes 
3. Từng cặp ký tự biểu diễn [ID][Vị trí].
4. Mảng 16 bytes đầu hàm chính là mảng đánh dấu (Tracker). Điều này ép buộc ta không được trùng lặp ID và trùng lặp Vị trí.

### Cuối cùng ta phân tích nốt hàm FUN_001020f0.c:

[FUN_001020f0.c](files/sun-temple/FUN_001020f0.c)

Sau khi input đi qua mảng kiểm tra định dạng, nó được truyền thẳng vào hàm FUN_001020f0. Tuy nhiên, ngay khi mở hàm này lên trong Ghidra, đập vào mắt ta là một cơn ác mộng Obfuscation với **Control Flow Flattening (CFF)**. Độ dài của hàm lên tới hàng trăm dòng, luồng thực thi bị băm nát và nhốt hoàn toàn trong một ma trận while(true) khổng lồ, được điều khiển bởi duy nhất một biến trạng thái iStack_14c:
```C
bVar1 = true;
uStack_d4 = 0;
lStack_78 = 0;
iStack_14c = 0x35785628;
code_r0x00103a87:
  do {
    while( true ) {
      while( true ) {
        // ... hàng chục tầng while(true) và if(iStack_14c == ...) lồng nhau ...
```
Đi lướt qua các state, ta thấy ngập tràn các phép toán bitwise (>> 4, & 0xf), tra cứu mảng tĩnh (**&UNK_00104070**,...), và các phép chia làm tròn số nguyên (/ 1000). Tỉ lệ obfuscation quá cao khiến việc trace từng dòng code bằng mắt thường là bất khả thi.

Tuy nhiên hãy nhớ lại rằng trong hàm main:
```C
uVar4 = (*(code *)PTR_FUN_00106060)(auStack_335); 
iStack_354 = 0x77269892;
if (0x341c6e < uVar4) {
    iStack_354 = 0x4a0c9460; 
}
```
Rõ ràng ta chỉ cần quan tâm đến giá trị trả về của nó có <= 0x341c6e hay không là đủ => Chúng ta hoàn toàn không cần hiểu chính xác logic hàm [FUN_001020f0.c](files/sun-temple/FUN_001020f0.c) ra sao!

**Ý tưởng**: Bê nguyên đoạn mã giả C của hàm này do Ghidra sinh ra và các mảng data tĩnh vào một file [sim.c](files/sun-temple/sim.c) rồi dùng GCC biên dịch nó thành một Thư viện động (sim.so), ta sẽ có ngay một hộp đen chỉ cần ném input vào, nó sẽ nhả kết quả ra để đem so sánh ngay lâp tức. Tiếp theo ta sử dụng thuật toán **Hill Climbing kết hợp Random Restart** để vét cạn toàn bộ trường hợp có thể của input, cụ thể như sau:
1. Khởi tạo ngẫu nhiên một mảng 12 ID vào 12 Vị trí.
2. Liên tục Đột biến (Mutate) bằng cách: đổi vị trí 2 ID cho nhau, hoặc vứt 1 ID đang xài để bốc 1 ID mới chưa dùng vào thay thế.
3. Ném qua Hộp đen chấm điểm. Nếu kết quả trả về nhỏ hơn hoặc bằng cấu hình cũ thì lấy đội hình mới và tiếp tục dò. Nếu cao hơn thì bỏ qua.
4. Nếu dò liên tục 1000 bước mà điểm không giảm (bị kẹt ở cực tiểu địa phương), thuật toán tự động Restart (quay lại Bước 1) với một mảng ngẫu nhiên mới.

Áp dụng ý tưởng trên ta có code tìm kiếm input thuận lợi: [solve.py](files/sun-temple/solve.py). Có input rồi ta sẽ ném lên server để lấy về flag: [solve2.py](files/sun-temple/solve2.py)

**FLAG: gigem{pr41s3_b3_th3_E7ERN4L_bl4z1n6_5UN}**
