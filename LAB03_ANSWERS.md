# Lab 03 คำตอบ
ชื่อ-สกุล: จักรพงษ์ ถนอมเมือง  รหัสนักศึกษา: 367402360082

## Q0
\$ git --version
git version 2.56.1.windows.1

\$ git config --list --global
user.name=jakkapong thanommueang
user.email=jakkapong.t@rmutsvmail.com
init.defaultbranch=main
pull.rebase=false
core.editor=code --wait

## Q1.1
b = 7 เพราะ บรรทัด +b = 7

## Q1.2
วิธีคัดลอกไฟล์ จะทำให้มีไฟล์เป็นจำนวนมาก ส่วนวิธีแพตช์ จะทำให้ไฟล์ระหว่างทางหายไป ไม่มีอะไรบันทึกไว้ว่าใครแก้และแก้เพราะอะไร

## Q2.1
?? (Untracked): หมายถึงไฟล์ใหม่ที่อยู่ใน Working Directory ซึ่ง Git ยังไม่เคยรู้จักหรือยังไม่ได้ติดตาม (Untracked files)
A (Added): หมายถึงไฟล์ใหม่ที่ถูกเพิ่มเข้าไปเตรียมไว้ในพื้นที่ Staging Area เรียบร้อยแล้ว (ผ่านคำสั่ง git add) เพื่อรอการบันทึกเวอร์ชัน (Commit)

## Q2.2
git diff: ใช้ดูส่วนต่าง (การเพิ่มหรือลบบรรทัด) ของไฟล์ที่กำลังแก้ไขอยู่ใน Working Directory ที่ยังไม่ได้สั่ง git add (เทียบระหว่าง Working Directory กับ Staging Area)
git diff --staged: ใช้ดูส่วนต่างของไฟล์ ที่ถูกสั่ง git add เข้าไปใน Staging Area แล้ว ซึ่งเป็นเนื้อหาชุดที่จะถูกบันทึกลงใน Commit ถัดไป (เทียบระหว่าง Staging Area กับ Commit ล่าสุดใน Repository)
ทำไม Git ต้องมี Staging Area: เพื่อให้นักพัฒนาสามารถ เลือกคัดกรองและจัดกลุ่มการแก้ไข ก่อนบันทึกเวอร์ชันจริง หากใน Working Directory มีการแก้ไขหลายไฟล์หรือหลายเรื่องปะปนกัน สามารถเลือก git add เฉพาะไฟล์ที่เกี่ยวข้องเข้า Staging Area เพื่อแยกบันทึกเป็น Commit ย่อย ๆ ที่สื่อความหมายชัดเจนได้ โดยไม่ต้องบันทึกทุกไฟล์ที่แก้ไขในเครื่องพร้อมกันทั้งหมด

## Q2.3
Commit ID เกิดจากการคำนวณค่าแฮช (Cryptographic Hash / SHA-1) จากข้อมูลทั้งหมดของการบันทึกเวอร์ชันนั้น
CI/CD Pipeline ใช้ Commit ID เป็นตัวอ้างอิงและกำหนดเวอร์ชันของโค้ดอย่างแม่นยำ เพื่อนำไปดำเนินการในขั้นตอนต่าง ๆ

## Q3.1
git restore <ไฟล์> ใช้สำหรับยกเลิกการแก้ไขไฟล์ใน Working Directory ที่ยังไม่ได้ทำการ git commit เพื่อดึงเนื้อหาเดิมจาก commit ล่าสุดกลับมาทับทันที ส่วน git revert <commit> ใช้เมื่อได้ทำการ git commit บันทึกเวอร์ชันที่ผิดพลาดลงในประวัติไปแล้ว โดยระบบจะสร้าง commit ตัวใหม่ขึ้นมาเพื่อย้อนกลับผลของการแก้ไขเดิมให้กลับมาถูกต้องโดยไม่ลบประวัติเดิมทิ้ง ทำให้ปลอดภัยต่อการทำงานร่วมกันเป็นทีมบน branch ที่แชร์กัน

## Q3.2
ไม่อยู่ และเพราะ การ revert จะคืนทุกอย่างตอนแก้ไข

## Q4.1
(Fast-forward): ระหว่างที่แยก branch feature/multiply ออกไปทำงาน branch main ไม่มีการ commit งานใหม่เพิ่มเลย ทำให้ประวัติของทั้งสอง branch เป็นเส้นตรงเดียวกัน เมื่อสั่ง merge Git จึงแค่เลื่อนตัวชี้ (Pointer) ของ main ตามไปข้างหน้ายัง commit ล่าสุดของ feature/multiply ได้ทันทีโดยไม่ต้องสร้าง commit ใหม่
(หมายเหตุ: อย่าลืมเติมคำอธิบายส่วนของ 4.2 ที่เกิด merge commit เพิ่มด้วย)

## Q4.2
<<<<<<< HEAD: จุดเริ่มต้นของเนื้อหาที่อยู่ใน branch ปัจจุบันที่เรากำลังทำงานอยู่ (ในที่นี้คือ main)
=======: เส้นแบ่งกึ่งกลางระหว่างเนื้อหาของฝั่งปัจจุบันด้านบน กับเนื้อหาของฝั่งที่กำลังจะนำมารวมด้านล่าง
>>>>>>> fix/title: จุดสิ้นสุดของเนื้อหาที่มาจาก branch fix/title ที่สั่ง merge เข้ามา
Git ไม่รวมให้เอง: เพราะทั้งสอง branch มีการแก้ไข ในไฟล์เดียวกันและตำแหน่งบรรทัดเดียวกัน แต่ใส่ข้อความไม่เหมือนกัน Git ไม่สามารถตัดสินใจแทนมนุษย์ได้ว่าควรเลือกเก็บข้อความของฝั่งไหน

## Q4.3
เมื่อ Push ขึ้น branch feature/*: ระบบ CI (Continuous Integration) จะทำงานอัตโนมัติเพื่อ ตรวจสอบคุณภาพและความถูกต้องของโค้ดเบื้องต้น เช่น สั่ง Build และรันชุดทดสอบทุกครั้งที่ push เพื่อยืนยันว่าโค้ดใหม่ใช้งานได้และไม่มีบั๊กก่อนที่จะนำไปรวมกับงานหลัก

## Q5.1
ใน Local VCS: เมื่อ User B บันทึกงาน (Check-in) ตามหลังโดยไม่อัปเดตข้อมูลล่าสุด ระบบจะบันทึกทับงานของ User A จนหายไป (หรือต้องใช้วิธี Lock ฐานข้อมูลไม่ให้ทำงานพร้อมกัน)
ใน Git (ข้อ 5.3): เมื่อ Computer A สั่ง git push ตามหลัง Computer B Git จะปฏิเสธการ push (! [rejected] ... fetch first) และไม่ยอมให้เขียนทับงานบนเซิร์ฟเวอร์ทันที แต่จะบังคับให้ Computer A สั่ง git pull เพื่อดึงงานล่าสุดของ Computer B ลงมารวม (Merge) ในเครื่องให้เรียบร้อยก่อน จึงจะอนุญาตให้ push ขึ้นเซิร์ฟเวอร์ได้

ผลลัพธ์สุดท้าย: งานของทั้งสองเครื่องอยู่ครบทั้งหมด

## Q5.2
ใน Local VCS: เมื่อ User B บันทึกงาน (Check-in) ตามหลังโดยไม่อัปเดตข้อมูลล่าสุด ระบบจะบันทึกทับงานของ User A จนหายไป
ใน Git (ข้อ 5.3): เมื่อ Computer A สั่ง git push ตามหลัง Computer B Git จะปฏิเสธการ push (! [rejected] ... fetch first) และไม่ยอมให้เขียนทับงานบนเซิร์ฟเวอร์ทันที แต่จะบังคับให้ Computer A สั่ง git pull เพื่อดึงงานล่าสุดของ Computer B ลงมารวม (Merge) ในเครื่องให้เรียบร้อยก่อน จึงจะอนุญาตให้ push ขึ้นเซิร์ฟเวอร์ได้

ถ้า GitHub ล่ม นักศึกษายัง commit ได้ตามปกติ เพราะในระบบ Distributed VCS การทำงานและบันทึกเวอร์ชัน (git add / git commit) จะบันทึกลงใน Local Repository (.git) ภายในเครื่องของนักศึกษาแบบ Offline

## Q6.1 ผล git log --oneline --graph --all --decorate
(วางผลลัพธ์จากคำสั่ง git log --oneline --graph --all --decorate ในเครื่องของคุณ)
*   e186119 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/jakkapongtha/devops-lab03--367402360082-
|\
| * be06ea7 feat: เพิ่มฟังก์ชัน power (จากเครื่อง B)
* | e803c3b docs: ระบุเวอร์ชันล่าสุดใน README (จากเครื่อง A)
|/
* be01567 (tag: v1.1.0) docs: เปลี่ยนชื่อเป็น Python Calculator
* ebcee6e docs: เปลี่ยนชื่อเป็น Simple Calculator
*   ddde102 Merge branch 'fix/title'
|\
| * 7b4d423 docs: เปลี่ยนชื่อเป็น Simple Calculator
* | 570775b docs: เปลี่ยนชื่อเป็น Python Calculator
|/
*   4af7678 Merge branch 'feature/divide'
|\
| * 390c02f feat: เพิ่มฟังก์ชัน divide
* | 528be85 docs: เพิ่มชื่อผู้จัดทำ
|/
* d8e4a7d feat: เพิ่มฟังก์ชัน multiply พร้อมเทสต์
* 275f040 Revert "refactor: ปรับปรุง subtract"
* d3084f6 refactor: ปรับปรุง subtract
* f5183f5 (tag: v1.0.0) docs: เพิ่มวิธีรันเทสต์ใน README
* 68a65b4 test: เพิ่ม unit test และ .gitignore
* f516577 feat: เพิ่มฟังก์ชัน add และ subtract

## Q6.2
commit ที่ทำให้เทสต์พังจะถูกตรวจพบเมื่อไร:
จะถูกตรวจพบทันทีที่มีการ git push โค้ดที่มี commit นั้นขึ้นไปยัง GitHub (หรือเมื่อเปิด Pull Request) เพราะทุกครั้งที่มีการ push ระบบ CI (GitHub Actions) 
จะถูกสั่งให้ทำงาน (Trigger) โดยอัตโนมัติเพื่อรันคำสั่งทดสอบ python -m unittest ทันที ทำให้พบข้อผิดพลาดตั้งแต่เนิ่น ๆ ก่อนที่จะถูกนำไป Merge หรือ Deploy 
ขึ้นระบบจริง

ตรวจสอบได้จากระบบบันทึกประวัติและ Audit Trail ของ Git / GitHub โดยดูจากข้อมูลที่ผูกติดมากับ Commit ID นั้น ๆ (ชื่อ-อีเมลของผู้เขียน user.name / user.
email และเวลาที่บันทึก)