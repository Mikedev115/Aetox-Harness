# อัปเดต Aetox

> คู่มือเดียวสำหรับคำถาม "จะอัปเป็นรุ่นใหม่ยังไง และถ้าอัปแล้วไม่ขึ้นต้องทำอะไร"
> วิธีติดตั้งครั้งแรกอยู่ที่ [README › ติดตั้ง](../README.th.md#ติดตั้ง) · English summary at the end

## ก่อนอื่น: รู้ว่าตัวเองใช้รุ่นไหน และลงมาทางไหน

เปิด **การตั้งค่า › เกี่ยวกับ Aetox Harness** จะเห็นสองบรรทัดที่ต้องใช้

- **เวอร์ชัน** เช่น `v1.11.104`
- **ช่องทางติดตั้ง** หนึ่งในสี่แบบ: *ติดตั้งด้วยตัวติดตั้ง* · *แบบพกพา แตกจากไฟล์ zip* · *ติดตั้งจาก Microsoft Store* · *ติดตั้งผ่าน Scoop*
  บน Linux ไฟล์ tar.gz พกพาก็ขึ้นว่า *แบบพกพา* ส่วน .deb ขึ้นว่า *ไม่ทราบวิธีติดตั้ง*

วิธีอัปเดตขึ้นกับช่องทาง ไม่ใช่กับรุ่น รุ่นล่าสุดดูได้ที่ [หน้า Releases](https://github.com/Mikedev115/Aetox-Harness/releases/latest)

## แอปบอกเองเมื่อมีรุ่นใหม่

แอปถามหารุ่นใหม่ประมาณ 20 วินาทีหลังเปิด แล้ววันละครั้งตลอดที่เปิดค้างไว้ ถ้ามี ตัวติดตั้งกับแบบพกพาจะ**โหลดให้เองเบื้องหลัง**
แล้วค่อยขึ้นการ์ด **v… พร้อมแล้ว** ที่มุมขวาล่าง พร้อมหัวข้อ "รุ่นนี้มีอะไร" ส่วน Scoop กับ .deb หรือถ้าโหลดเบื้องหลังไม่สำเร็จ
จะขึ้นการ์ด **มี Aetox Harness v… แล้ว** ให้คุณอัปเอง ถ้าตรวจไม่สำเร็จ (ไม่มีเน็ต GitHub ไม่ตอบ) แอปจะเงียบ
ไม่ขึ้นอะไร อยากถามเองเมื่อไรก็กด **ตรวจหาการอัปเดต** ในหน้าเกี่ยวกับ Aetox Harness

แอป**ไม่รีสตาร์ทเองจนกว่าคุณจะกด** และทุกไฟล์ที่โหลดมาจะถูกตรวจลายเซ็นกับค่าแฮชก่อนใช้ ไฟล์ที่ตรวจไม่ผ่านจะถูกทิ้ง
รุ่นที่ใช้อยู่ไม่ถูกแตะ ไม่อยากให้ตรวจหรือโหลดเอง ตั้งตัวแปรสภาพแวดล้อม `AETOX_DISABLE_UPDATE_CHECK=1`

## อัปเดตตามช่องทาง

### ตัวติดตั้ง (ลงใน Program Files)

1. ปกติแอปโหลดให้เองแล้ว ถ้าการ์ดยังเป็น **มี Aetox Harness v… แล้ว** ให้กด **ดาวน์โหลด**
   (ในหน้าเกี่ยวกับ Aetox Harness ปุ่มชื่อ **ดาวน์โหลดอัปเดต**) ใช้งานต่อได้ระหว่างโหลด
2. การ์ดขึ้น **v… พร้อมแล้ว** กด **รีสตาร์ทเพื่ออัปเดต** ตอนที่สะดวก
   ถ้าเอเจนกำลังทำงานอยู่ แอปจะยังไม่ยอมรีสตาร์ท รอให้จบแล้วค่อยกด
3. แอปปิดตัว Windows เด้งหน้าต่างขอสิทธิ์ผู้ดูแล (UAC) **กด Yes** ตัวติดตั้งรันเงียบ ๆ ไม่กี่วินาที แล้วแอปเปิดกลับมาเอง
4. เช็กว่า **เวอร์ชัน** ในหน้าเกี่ยวกับ Aetox Harness เป็นเลขใหม่แล้ว

ยังไม่สะดวกรีสตาร์ท กด **ไว้ก่อน** หรือปิดแอปไปได้เลย ไฟล์ที่โหลดไว้จะรออยู่ เปิดแอปครั้งหน้าการ์ดขึ้น
**พร้อมแล้ว** ให้กดรีสตาร์ทได้ทันทีโดยไม่ต้องโหลดใหม่ ถ้าระหว่างนั้นมีรุ่นที่ใหม่กว่าออกมาอีก แอปจะทิ้งไฟล์เก่าแล้วเสนอรุ่นล่าสุดแทน

**ทางมือ** (ใช้ได้เสมอ): ปิด Aetox ให้หมด แล้วรัน
[aetox-amd64-installer.exe รุ่นล่าสุด](https://github.com/Mikedev115/Aetox-Harness/releases/latest/download/aetox-amd64-installer.exe)
ทับของเดิม

### แบบพกพา (zip)

1. แอปโหลดเอง (หรือกด **ดาวน์โหลด** ถ้าการ์ดยังถาม) ตรวจ แล้วสลับ `aetox.exe` กับ `aetox-engine.exe` ในโฟลเดอร์เดิมให้ทั้งคู่
2. กด **รีสตาร์ทเพื่ออัปเดต** หรือปิดแอปตามปกติแล้วเปิดใหม่ทีหลัง ตอนเปิดครั้งถัดไปจะเป็นรุ่นใหม่ ไม่ต้องใช้สิทธิ์ผู้ดูแล

**ทางมือ:** ปิด Aetox โหลด
[zip รุ่นล่าสุด](https://github.com/Mikedev115/Aetox-Harness/releases/latest/download/aetox-windows-amd64-portable.zip)
แล้วแตกทับโฟลเดอร์เดิม ต้องได้**ทั้งสองไฟล์** จากรุ่นเดียวกัน เอาแค่ `aetox.exe` ไฟล์เดียวไม่ได้ ตัวหน้าต่างกับ engine
ต่างรุ่นกันคุยกันไม่รู้เรื่อง

### Microsoft Store

Windows อัปเดตให้เอง แอปไม่โหลดอะไรเอง ถ้ายังไม่ได้รุ่นล่าสุด ปิด Aetox แล้วไปที่
**Microsoft Store › ไลบรารี › รับการอัปเดต** รุ่นใหม่ถึง Store ช้ากว่า GitHub ได้ถึงหนึ่งวัน เพราะไมโครซอฟท์ตรวจก่อนปล่อย

### Scoop

```powershell
scoop update aetox
scoop update aetox-cli   # ถ้าลงคอนโซลไว้ด้วย
```

manifest ของ Scoop ตามหลังหน้า Releases ไม่กี่ชั่วโมงหลังรุ่นออก ถ้า `scoop update` ยังบอกว่าเป็นรุ่นล่าสุด ลองใหม่ทีหลัง

### Aetox CLI

คอนโซลเต็มจอบอกใต้หัวจอเมื่อมีรุ่นใหม่ พร้อมวิธีอัปตามที่ลงไว้ แต่ไม่โหลดให้เอง

- **ตัวติดตั้ง:** รัน [aetox-cli-setup.exe รุ่นล่าสุด](https://github.com/Mikedev115/Aetox-Harness/releases/latest/download/aetox-cli-setup.exe) ทับของเดิม
- **zip:** แตก [aetox-cli-windows-amd64.zip รุ่นล่าสุด](https://github.com/Mikedev115/Aetox-Harness/releases/latest/download/aetox-cli-windows-amd64.zip) ทับโฟลเดอร์เดิม
- **Scoop:** `scoop update aetox-cli`

### Linux

- **tar.gz พกพา:** เหมือนแบบพกพาบน Windows แอปโหลด ตรวจ และสลับไฟล์ในโฟลเดอร์เดิมให้ แล้วกด **รีสตาร์ทเพื่ออัปเดต**
- **.deb:** การ์ดมีปุ่ม **เปิดหน้าดาวน์โหลด** โหลด .deb รุ่นใหม่แล้วรัน `sudo apt install ./aetox_*_amd64.deb`

## ข้อมูลไม่หายตอนอัปเดต

แชต ความจำ คีย์ ผู้ให้บริการ และการตั้งค่าอยู่ใน `%APPDATA%\Aetox` (Linux: `~/.config/aetox`) ไม่ได้อยู่ในโฟลเดอร์โปรแกรม
ทุกช่องทางข้างบนแทนแค่ตัวโปรแกรม ยกเว้น Store ที่ Windows ให้โฟลเดอร์ข้อมูลแยกของตัวเอง
**อย่าย้ายช่องทางไปมา** (เช่น จากตัวติดตั้งไป Store) ถ้าไม่จำเป็น เพราะข้อมูลจะไม่ตามไปเอง

## อัปแล้วไม่ขึ้น: ไล่ตามอาการ

| อาการ | ทำไม | ทำอะไร |
|:---|:---|:---|
| กดรีสตาร์ทแล้วแอปกลับมาเป็นรุ่นเดิม การ์ดขึ้น **พร้อมแล้ว** อีก | ตัวติดตั้งถึง 1.9.8 ข้ามไฟล์ `aetox.exe` ไปเงียบ ๆ ถ้ามีโปรแกรมอื่นเปิดค้างไว้ แก้แล้วใน [1.9.9](release-notes/v1.9.9.md) | ปิด Aetox ให้หมด (ดูใน Task Manager ว่าไม่มี `aetox.exe` เหลือ) แล้วรันตัวติดตั้งรุ่นล่าสุดเองตาม**ทางมือ**ข้างบน |
| การ์ดบอกว่าตัวติดตั้งแทนที่ตัวโปรแกรมไม่ได้ | มีโปรแกรมอื่นเปิดไฟล์ของ Aetox ค้างอยู่ | ปิด Aetox ให้หมดแล้วกดรีสตาร์ทอีกครั้ง ไม่หายก็ใช้ทางมือ |
| การ์ดบอกว่าหน้าต่างขอสิทธิ์ผู้ดูแลถูกยกเลิก | กด No หรือปิดหน้าต่าง UAC | กดรีสตาร์ทอีกครั้ง แล้วกด **Yes** |
| การ์ดบอกว่าตัวติดตั้งจบด้วยรหัสตัวเลข | ตัวติดตั้งเขียนไฟล์ไม่ได้ ไม่มีอะไรถูกเปลี่ยน | ปิด Aetox ให้หมดแล้วลองรีสตาร์ทใหม่ ไม่หายก็ใช้ทางมือ |
| **ไม่ได้รับข้อมูลเลยนาน 60 วินาที** | เน็ตหลุดระหว่างโหลด | กด **ลองอีกครั้ง** โหลดใหม่ตั้งแต่ต้น ไม่มีอะไรเสียหาย |
| **อัปเดตไม่สำเร็จ** อื่น ๆ | ข้อความต่อท้ายบอกเหตุ | รุ่นที่ใช้อยู่ยังครบ ใช้ต่อได้ ลองอีกครั้ง หรือใช้ทางมือ |
| ไม่มีการ์ดเลยทั้งที่มีรุ่นใหม่ | ตรวจไม่สำเร็จ (แอปเงียบไว้) หรือปิดการตรวจไว้ด้วย `AETOX_DISABLE_UPDATE_CHECK` | กด **ตรวจหาการอัปเดต** ในหน้าเกี่ยวกับ Aetox Harness จะเห็นเหตุผล |
| Windows Defender กักไฟล์หลังอัปเดต หรือแอปขึ้นว่า **ไม่พบ aetox-engine.exe** | คำตัดสินผิดของ Defender กับไฟล์ใหม่ | เปิด **Windows Security › Protection history** หารายการของ Aetox กด **Restore** แล้ว **Allow on device** จากนั้นกด **เริ่มเครื่องยนต์ใหม่** ในแอป หรือติดตั้งซ้ำ แล้ว[แจ้งปัญหา](https://github.com/Mikedev115/Aetox-Harness/issues) |

ยังไม่หาย: **การตั้งค่า › เกี่ยวกับ Aetox Harness › แจ้งปัญหา** แอปกรอกรุ่น ระบบ และบันทึกล่าสุดให้ คุณเห็นทุกบรรทัดก่อนส่ง

---

## English summary

Check **Settings › About Aetox Harness** for your version and install channel. The app looks for a new release about
20 s after it opens and daily after that. The installer and portable copies download it in the background, then show a
card; nothing restarts until you press it, and every file is signature- and hash-checked before use. If the background
download fails, the card offers *Download* instead. `AETOX_DISABLE_UPDATE_CHECK=1` turns the check and the download off.

- **Installer:** *Restart to update* → press **Yes** at the Windows admin prompt; the app reopens on
  the new build. Manual way: close Aetox and run the
  [latest installer](https://github.com/Mikedev115/Aetox-Harness/releases/latest/download/aetox-amd64-installer.exe) over it.
- **Portable zip:** the download swaps both exes in place; the next launch is the new build. Manually, extract the
  latest zip over the folder — both files, always from the same release.
- **Microsoft Store:** Windows updates it (Store › Library › Get updates).
- **Scoop:** `scoop update aetox` (and `aetox-cli`).
- **Aetox CLI:** run the latest `aetox-cli-setup.exe` over it, or extract the latest `aetox-cli-windows-amd64.zip` over
  the folder. The full-screen console says when a newer release is out.
- **Linux:** the portable tar.gz updates itself like the portable zip. For the .deb, the card opens the download page;
  then `sudo apt install ./aetox_*_amd64.deb`.

Your data lives in `%APPDATA%\Aetox` (Linux: `~/.config/aetox`) and survives every update. If a restart brings back the same build
(installers up to 1.9.8 could silently skip a held `aetox.exe`; fixed in 1.9.9), close Aetox completely and run the
latest installer yourself. If the app says it cannot find `aetox-engine.exe`, Windows Defender most likely quarantined it:
open **Windows Security › Protection history**, press **Restore**, then **Allow on device**, and start the engine again.
