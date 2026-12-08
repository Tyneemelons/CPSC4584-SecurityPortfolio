Script started on 2026-12-08 02:10:39+00:00 [TERM="xterm" TTY="/dev/pts/0" COLUMNS="66" LINES="48"]
[?2004h]0;Tyree-academy@webshell: ~/saved_files/evidenceTyree-academy@webshell:~/saved_files/evidence$ [7mcd ~/saved_files[27m
[7mgrep -n "Set-Cookie" evidence/http.txt[27m
[7mgrep -n -B3 -A3 "Set-Cookie" evidence/http.txt[27m[A[A cd ~/saved_files
grep -n "Set-Cookie" evidence/http.txt
grep -n -B3 -A3 "Set-Cookie" evidence/http.txt
[?2004l[32m[K12[m[K[36m[K:[m[K[01;31m[KSet-Cookie[m[K: MHS_K7R9=fb5ee51cedf3af39607f695b; HttpOnly; SameSite=Lax
[32m[K9[m[K[36m[K-[m[K
[32m[K10[m[K[36m[K-[m[KHTTP/1.1 302 Found
[32m[K11[m[K[36m[K-[m[KLocation: /portal/k7r9x2m4
[32m[K12[m[K[36m[K:[m[K[01;31m[KSet-Cookie[m[K: MHS_K7R9=fb5ee51cedf3af39607f695b; HttpOnly; SameSite=Lax
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mexit[27m
[7mcd ~/saved_files[27m
[7mmv evidence/terminal-evidence.md terminal-evidence.md[27m
[7mscript -q terminal-evidence.md[27m[A[A[A_files$ exit
cd ~/saved_files
mv evidence/terminal-evidence.md terminal-evidence.md
script -q terminal-evidence.md
[?2004lexit

Script done on 2026-12-08 02:12:17+00:00 [COMMAND_EXIT_CODE="0"]
Script started on 2026-12-08 02:18:20+00:00 [TERM="xterm" TTY="/dev/pts/0" COLUMNS="66" LINES="48"]
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [7mgrep -ni "union\|or 1=1\|or [27m[7m'[27m[7m'1'='1'\|1=1" evidence/access.log[27m[Ales$ grep -ni "union\|or 1=1\|or '1'='1'\|1=1" evidence/access.log
[?2004l[32m[K2[m[K[36m[K:[m[K462529 192.0.2.87 GET /appointments?last_name=%27%20[01;31m[KUNION[m[K%20SELECT%20NULL%2C6538%2CNULL%20-- HTTP/1.1
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mgrep -ni "union\|or 1=1\|or [27m[7m'[27m[7m'1'='1'\|1=1" evidence/access.log[27m[Ales$ grep -ni "union\|or 1=1\|or '1'='1'\|1=1" evidence/access.log
[?2004l[32m[K2[m[K[36m[K:[m[K462529 192.0.2.87 GET /appointments?last_name=%27%20[01;31m[KUNION[m[K%20SELECT%20NULL%2C6538%2CNULL%20-- HTTP/1.1
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mpython3 -c "from urllib.pars[27m[7me[27m[7me import unquote; print(unquote('%27%20UNION%20SELECT%20NULL%2C653[27m[7m8[27m[7m8%2CNULL%20--'))"[27m[A[Ashell:~/saved_files$ python3 -c "from urllib.parse import unquote; print(unquote('%27%20UNION%20SELECT%20NULL%2C6538%2CNULL%20--'))"
[?2004l' UNION SELECT NULL,6538,NULL --
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mcat -n evidence/access.log[27mcat -n evidence/access.log
[?2004l     1	904554 192.0.2.101 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
     2	462529 192.0.2.87 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C6538%2CNULL%20-- HTTP/1.1
     3	945934 192.0.2.28 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
     4	725273 192.0.2.134 GET /appointments?last_name=Smith HTTP/1.1
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [7mfile evidence/monitor.elf[27m
[7mxxd -l 4 evidence/monitor.elf[27m
[7mreadelf -h evidence/monitor.elf[27m
[7mstrings evidence/monitor.elf | grep "MHS-BIN-"[27m
[7msha256sum evidence/monitor.elf[27m[A[A[A[A_files$ file evidence/monitor.elf
xxd -l 4 evidence/monitor.elf
readelf -h evidence/monitor.elf
strings evidence/monitor.elf | grep "MHS-BIN-"
sha256sum evidence/monitor.elf
[?2004levidence/monitor.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=aa8880cb4cd0447ea97e9a70ea132b321314924c, for GNU/Linux 3.2.0, not stripped
00000000: [1;31m7f[0m[1;32m45[0m [1;32m4c46[0m                   [1;31m            [0m [1;31m.[0m[1;32mELF[0m
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27
[01;31m[KMHS-BIN-[m[K7272a64381504708
309102263ddf2a61ab90c607d84b4610d54204df4dfc343baeb233b764f3bf38  evidence/monitor.elf
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mcat evidence/memory-layout.t[27m[7mx[27m[7mxt[27m[Aree-academy@webshell:~/saved_files$ cat evidence/memory-layout.txt
[?2004lBuffer starts at offset 0, capacity 64 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mxxd evidence/memory.hex | he[27m[7ma[27m[7mad -10[27m[Aacademy@webshell:~/saved_files$ xxd evidence/memory.hex | head -10
[?2004l00000000: 3930 2039 3020 3930 2039 3020 3930 2039  90 90 90 90 90 9
00000010: 3020 3930 2039 3020 3930 2039 3020 3930  0 90 90 90 90 90
00000020: 2039 3020 3930 2039 3020 3431 2034 3120   90 90 90 41 41 
00000030: 3431 2034 3120 3431 2034 3120 3431 2034  41 41 41 41 41 4
00000040: 3120 3431 2034 3120 3431 2034 3120 3431  1 41 41 41 41 41
00000050: 2034 3120 3431 2034 3120 3431 2034 3120   41 41 41 41 41 
00000060: 3431 2034 3120 3431 2034 3120 3431 2034  41 41 41 41 41 4
00000070: 3120 3431 2034 3120 3431 2034 3120 3431  1 41 41 41 41 41
00000080: 2034 3120 3431 2034 3120 3431 2034 3120   41 41 41 41 41 
00000090: 3431 2034 3120 3431 2034 3120 3431 2034  41 41 41 41 41 4
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mpython3 -c "[27m
[7mdata = open('evidence/memory.hex','rb').read()[27m
[7mprint('total length:', len(data))[27m
[7mprint('first 16 bytes:', data[:16].hex())[27m
[7mprint('bytes 64-71 (frame+retaddr):', data[64:72].hex())[27m
[7mprint('last 8 bytes:', data[-8:])[27m
[7mprint('last 8 bytes hex:', data[-8:].hex())[27m
[7m"[27m[A[A[A[A[A[A[Ayree-academy@webshell:~/saved_files$ python3 -c "
data = open('evidence/memory.hex','rb').read()
print('total length:', len(data))
print('first 16 bytes:', data[:16].hex())
print('bytes 64-71 (frame+retaddr):', data[64:72].hex())
print('last 8 bytes:', data[-8:])
print('last 8 bytes hex:', data[-8:].hex())
"
[?2004ltotal length: 240
first 16 bytes: 39302039302039302039302039302039
bytes 64-71 (frame+retaddr): 3120343120343120
last 8 bytes: b'1 36 31\n'
last 8 bytes hex: 312033362033310a
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mpython3 -c "[27m
[7mtext = open('evidence/memory.hex').read()[27m
[7mhexpairs = text.split()[27m
[7mdata = bytes(int(h, 16) for h in hexpairs)[27m
[7mprint('total length:', len(data))[27m
[7mprint('first 16 bytes:', data[:16].hex())[27m
[7mprint('bytes 64-71 (frame+retaddr):', data[64:72].hex())[27m
[7mprint('last 8 bytes raw:', data[-8:])[27m
[7mprint('last 8 bytes hex:', data[-8:].hex())[27m

[7m# count leading NOPs (0x90) at offset 0[27m
[7mcount = 0[27m
[7mfor b in data:[27m
[7m    if b == 0x90:[27m
[7m        count += 1[27m
[7m    else:[27m
[7m        break[27m
[7mprint('leading 0x90 count:', count)[27m

[7mprint('buffer boundary (fixed by layout file):', 64)[27m
[7mprint('bytes outside buffer+frame+retaddr (72):', len(data) - 72)[27m
[7m"[27m[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[Ayree-academy@webshell:~/saved_files$ python3 -c "
text = open('evidence/memory.hex').read()
hexpairs = text.split()
data = bytes(int(h, 16) for h in hexpairs)
print('total length:', len(data))
print('first 16 bytes:', data[:16].hex())
print('bytes 64-71 (frame+retaddr):', data[64:72].hex())
print('last 8 bytes raw:', data[-8:])
print('last 8 bytes hex:', data[-8:].hex())

# count leading NOPs (0x90) at offset 0
count = 0
for b in data:
    if b == 0x90:
        count += 1
    else:
        break
print('leading 0x90 count:', count)

print('buffer boundary (fixed by layout file):', 64)
print('bytes outside buffer+frame+retaddr (72):', len(data) - 72)
"
[?2004ltotal length: 80
first 16 bytes: 90909090909090909090909090904141
bytes 64-71 (frame+retaddr): 42424242e783b214
last 8 bytes raw: b'6dc80161'
last 8 bytes hex: 3664633830313631
leading 0x90 count: 14
buffer boundary (fixed by layout file): 64
bytes outside buffer+frame+retaddr (72): 8
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mpython3 -c "[27m
[7mimport struct[27m
[7mtext = open('evidence/memory.hex').read()[27m
[7mdata = bytes(int(h, 16) for h in text.split())[27m
[7mretaddr = struct.unpack('<I', data[68:72])[0][27m
[7mprint(hex(retaddr))[27m
[7m"[27m[A[A[A[A[A[Ayree-academy@webshell:~/saved_files$ python3 -c "
import struct
text = open('evidence/memory.hex').read()
data = bytes(int(h, 16) for h in text.split())
retaddr = struct.unpack('<I', data[68:72])[0]
print(hex(retaddr))
"
[?2004l0x14b283e7
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mfile evidence/pharma.elf[27m
[7mxxd -l 4 evidence/pharma.elf[27m
[7mstrings evidence/pharma.elf | grep -E "https://"[27m
[7mstrings evidence/pharma.elf | grep "/tmp/"[27m
[7mstrings evidence/pharma.elf | grep "ENC:"[27m
[7msha256sum evidence/pharma.elf[27m[A[A[A[A[Ad_files$ file evidence/pharma.elf
xxd -l 4 evidence/pharma.elf
strings evidence/pharma.elf | grep -E "https://"
strings evidence/pharma.elf | grep "/tmp/"
strings evidence/pharma.elf | grep "ENC:"
sha256sum evidence/pharma.elf
[?2004levidence/pharma.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=14feb14d18773d388c620e5c8053d507e363e7cd, for GNU/Linux 3.2.0, not stripped
00000000: [1;31m7f[0m[1;32m45[0m [1;32m4c46[0m                   [1;31m            [0m [1;31m.[0m[1;32mELF[0m
[01;31m[Khttps://[m[Knode-k7r9x2m4.example.invalid/update
[01;31m[K/tmp/[m[K.k7r9x2m4.pid
[01;31m[KENC:[m[KTUhTLVJFVi1lNDczZmVmYWNmYjkwMjUw
6f5276448a2f0dd9553878d6bfcf9f66a7399fa93e1c1ef71cc547c72bcb33f8  evidence/pharma.elf
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mecho "TUhTLVJFVi1lNDczZmVmYW[27m[7mN[27m[7mNmYjkwMjUw" | base64 -d[27m[A~/saved_files$ echo "TUhTLVJFVi1lNDczZmVmYWNmYjkwMjUw" | base64 -d
[?2004lMHS-REV-e473fefacfb90250[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7msha256sum evidence/wallet_hi[27m[7ms[27m[7mstory.csv[27m
[7mcat evidence/ledger-tip.txt[27m
[7mhead -10 evidence/wallet_history.csv[27m[A[A[A$ sha256sum evidence/wallet_history.csv
cat evidence/ledger-tip.txt
head -10 evidence/wallet_history.csv
[?2004l71626ee619314bb7361ddedae90514eefea0c560fe4af308a6d3e5b05c10648e  evidence/wallet_history.csv
900000
id,type,amount_sats,height,receipt_ref,fee_sats
RK7R91,receipt,86091,899990,,0
RK7R92,receipt,44871,899991,,0
RK7R93,receipt,21744,899992,,0
TK7R91,transfer,85694,899995,RK7R91,397
TK7R92,transfer,44671,899996,RK7R92,200
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mcat evidence/wallet_history.[27m[7mc[27m[7mcsv[27m[Aee-academy@webshell:~/saved_files$ cat evidence/wallet_history.csv
[?2004lid,type,amount_sats,height,receipt_ref,fee_sats
RK7R91,receipt,86091,899990,,0
RK7R92,receipt,44871,899991,,0
RK7R93,receipt,21744,899992,,0
TK7R91,transfer,85694,899995,RK7R91,397
TK7R92,transfer,44671,899996,RK7R92,200
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mpython3 -c "[27m
[7mimport csv[27m

[7mwith open('evidence/wallet_history.csv') as f:[27m
[7m    rows = list(csv.DictReader(f))[27m

[7mreceipts = [r for r in rows if r['type'] == 'receipt'][27m
[7mtransfers = [r for r in rows if r['type'] == 'transfer'][27m

[7mtotal_incoming = sum(int(r['amount_sats']) for r in receipts)[27m
[7mprint('total incoming:', total_incoming)[27m

[7mreferenced = {t['receipt_ref'] for t in transfers}[27m
[7munmatched = [r for r in receipts if r['id'] not in referenced][27m
[7mprint('unmatched receipts:', [(r['id'], r['height']) for r in unma[27m[7mt[27m[7mtched])[27m

[7mif transfers:[27m
[7m    first_transfer = min(transfers, key=lambda t: int(t['height'])[27m[7m)[27m[7m)[27m
[7m    print('first onward transfer:', first_transfer['id'], 'fee:', [27m[7mf[27m[7mfirst_transfer['fee_sats'])[27m
[7m"[27m[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[Ayree-academy@webshell:~/saved_files$ python3 -c "
import csv

with open('evidence/wallet_history.csv') as f:
    rows = list(csv.DictReader(f))

receipts = [r for r in rows if r['type'] == 'receipt']
transfers = [r for r in rows if r['type'] == 'transfer']

total_incoming = sum(int(r['amount_sats']) for r in receipts)
print('total incoming:', total_incoming)

referenced = {t['receipt_ref'] for t in transfers}
unmatched = [r for r in receipts if r['id'] not in referenced]
print('unmatched receipts:', [(r['id'], r['height']) for r in unmatched])

if transfers:
    first_transfer = min(transfers, key=lambda t: int(t['height']))
    print('first onward transfer:', first_transfer['id'], 'fee:', first_transfer['fee_sats'])
"
[?2004ltotal incoming: 152706
unmatched receipts: [('RK7R93', '899992')]
first onward transfer: TK7R91 fee: 397
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ [K[7mcat final-exam.md[27mcat final-exam.md
[?2004l# Final exam

Exam ID: MHS-F26-K7R9X2M4

## 08 Web traffic
08.status:
08.cookie:
08.token:
08.redirect:
08.missing:

## 09 SQL evidence
09.event:
09.input:
09.source:
09.tautology:
09.normal:

## 10 Binary inspection
10.magic:
10.entry:
10.machine:
10.marker:
10.hash:

## 11 Memory evidence
11.boundary:
11.return:
11.nops:
11.outside:
11.marker:

## 12 Reverse engineering
12.magic:
12.network:
12.path:
12.decoded:
12.hash:

## 13 Ledger evidence
13.hash:
13.total:
13.unmatched:
13.confirmations:
13.fee:
[?2004h]0;Tyree-academy@webshell: ~/saved_filesTyree-academy@webshell:~/saved_files$ exit
[?2004lexit

Script done on 2026-12-08 02:36:40+00:00 [COMMAND_EXIT_CODE="0"]
