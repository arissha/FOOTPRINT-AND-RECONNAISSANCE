# 🕵️‍♂️ Cybersecurity Lab: Footprinting & Reconnaissance

This repository documents a forensic walkthrough of identifying hidden data, verifying file integrity, and uncovering masked file types (Steganography) using industry-standard tools.

## 🛠 Tools Used
* **ExifTool:** Metadata extraction and analysis.
* **Binwalk / S.A.F.E. Forensics:** Signature scanning and automated string extraction.
* **Hex Editor:** Manual byte-level inspection and file signature verification.
* **LSB Analyzer:** Least Significant Bit analysis for steganography detection.

---

## 🔍 Phase 1: Metadata Analysis (`ocean.jpg`)
In this phase, I performed a reconnaissance scan on `ocean.jpg` to identify administrative notes or hidden comments.

* **Finding:** A hidden "Comment" field was discovered in the metadata.
* **Flag Discovered:** `THIS IS THE HIDDEN FLAG`
* **Technical Takeaway:** Metadata can often "leak" sensitive information or flags left behind during the development or transfer process.

<img width="624" height="224" alt="image" src="https://github.com/user-attachments/assets/77d960c6-130d-45f7-8ae4-eaeb858adda6" />


---

## 🔍 Phase 2: Polyglot & String Extraction (`dog.jpg`)
I analyzed `dog.jpg` to check for "Polyglot" files—files that act as one format but contain another hidden file system.

* **Signature Analysis:** The tool identified the file as a JPEG but flagged a **HIDDEN ZIP ARCHIVE** embedded within the bytes.
* **String Search:** Running a string extraction scan returned **1,097 strings**.
* **Hidden Content:** Inside the strings, I located a reference to `hidden_text.txt` followed by the flag: `THIS IS A HIDDEN FLAG`.

<img width="515" height="206" alt="image" src="https://github.com/user-attachments/assets/06605b1f-77e6-4141-b970-313ccc2580a5" /> 
<br>
<img width="344" height="176" alt="image" src="https://github.com/user-attachments/assets/8b40edd1-68ca-4ccb-be15-bd884fefc4fd" />



---

## 🔍 Phase 3: Executable Masking & LSB Analysis (`solitaire.exe`)
This task focused on identifying files using deceptive extensions to hide their true nature.

* **Heuristic Scan:** Although named `solitaire.exe`, forensic analysis confirmed the file was actually a **PNG Image**.
* **Visual Analysis:** Using an LSB (Least Significant Bit) noise layer tool, high-density noise was detected in the image, confirming that secondary data was hidden within the pixel values.

 <img width="557" height="404" alt="image" src="https://github.com/user-attachments/assets/c26ef07e-2848-4b2b-b9e7-5236e26cf43b" />




---

## 🔍 Phase 4: Manual Hex Inspection (`computer.jpg`)
 I used a Hex Editor to manually verify the file structure and locate embedded keys.

### 📊 Forensic Findings
| Attribute | Value |
| :--- | :--- |
| **File Name** | `computer.jpg` |
| **Header (Start)** | `FF D8 FF` (Standard JPEG Signature) |
| **Trailer (End)** | `FF D9` (End of Image Marker) |
| **Hidden Key** | `kEY` |
| **Key Location** | `0x00037D6B` |

* **Analysis:** Finding the `FF D8` header and `FF D9` trailer at the very end confirms the file is not corrupted. The string `kEY` (Hex: `6B 45 59`) was found buried within the data segments, proving the information was injected into the file.

<img width="624" height="133" alt="image" src="https://github.com/user-attachments/assets/630de7a5-9008-4b05-b9f2-7a96cdb1c2b4" />
<br>
<img width="255" height="83" alt="image" src="https://github.com/user-attachments/assets/55a1ef6a-3439-47b8-b6f6-6d323b5fd00e" />


## 🔍 PHASE 5: Extension Mismatch Identification (`rubiks.jpg`)
**Objective:** Verify file identity through signature analysis.

* **Method:** Analyzed the file header for magic bytes.
* **Finding:** The file was named `rubiks.jpg`, but the magic bytes confirmed it is a **PNG**.
* **Technical Note:** This is a common reconnaissance technique used to hide files from basic OS search filters.
<img width="609" height="287" alt="image" src="https://github.com/user-attachments/assets/158bfb31-6063-43c3-b504-b8400730a65a" />







---

## 🏁 Conclusion
This walkthrough demonstrates that file extensions are not definitive proof of a file's content. Through **Footprinting and Reconnaissance**, we can utilize hex analysis and metadata tools to uncover hidden archives, masked identities, and embedded secret strings.
