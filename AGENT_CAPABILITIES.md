# GitHub Copilot Agent Capabilities / ความสามารถของ GitHub Copilot Agent

## Overview / ภาพรวม

GitHub Copilot Agents are advanced AI-powered coding assistants that can help you with a wide range of software development tasks. They have strong coding skills and are familiar with several programming languages.

GitHub Copilot Agents เป็นผู้ช่วยเขียนโค้ดที่ขับเคลื่อนด้วย AI ขั้นสูง ที่สามารถช่วยคุณในงานการพัฒนาซอฟต์แวร์ที่หลากหลาย มีทักษะการเขียนโค้ดที่แข็งแกร่งและคุ้นเคยกับภาษาโปรแกรมหลายภาษา

## Core Capabilities / ความสามารถหลัก

### 1. Code Understanding and Analysis / การทำความเข้าใจและวิเคราะห์โค้ด

- **Read and analyze code**: Agents can view, understand, and analyze existing code in your repository
- **Navigate codebases**: Explore directory structures, find specific files, and understand project organization
- **Review code changes**: Examine diffs, commits, and pull requests to understand what has changed

**อ่านและวิเคราะห์โค้ด**: Agents สามารถดู เข้าใจ และวิเคราะห์โค้ดที่มีอยู่ใน repository ของคุณ
**นำทางโค้ดเบส**: สำรวจโครงสร้างไดเรกทอรี ค้นหาไฟล์เฉพาะเจาะจง และเข้าใจการจัดระเบียบโปรเจกต์
**ตรวจสอบการเปลี่ยนแปลงโค้ด**: ตรวจสอบ diffs, commits และ pull requests เพื่อเข้าใจว่ามีอะไรเปลี่ยนแปลง

### 2. Code Editing and Modification / การแก้ไขและปรับเปลี่ยนโค้ด

- **Create new files**: Generate new source files, configuration files, and documentation
- **Edit existing files**: Make precise, surgical changes to existing code with minimal modifications
- **Refactor code**: Improve code structure while maintaining functionality
- **Fix bugs**: Identify and fix issues in the code
- **Add features**: Implement new functionality as requested

**สร้างไฟล์ใหม่**: สร้างไฟล์ซอร์สโค้ด ไฟล์คอนฟิก และเอกสารใหม่
**แก้ไขไฟล์ที่มีอยู่**: ทำการเปลี่ยนแปลงที่แม่นยำและเจาะจงกับโค้ดที่มีอยู่ด้วยการแก้ไขที่น้อยที่สุด
**ปรับโครงสร้างโค้ด**: ปรับปรุงโครงสร้างโค้ดในขณะที่รักษาฟังก์ชันการทำงานไว้
**แก้ไขบัก**: ระบุและแก้ไขปัญหาในโค้ด
**เพิ่มฟีเจอร์**: พัฒนาฟังก์ชันการทำงานใหม่ตามที่ขอ

### 3. Testing and Validation / การทดสอบและตรวจสอบ

- **Run tests**: Execute existing test suites to validate code changes
- **Create tests**: Write new unit tests, integration tests, and end-to-end tests
- **Debug failures**: Analyze test failures and fix issues
- **Validate functionality**: Manually verify that changes work as expected

**รันการทดสอบ**: รันชุดการทดสอบที่มีอยู่เพื่อตรวจสอบการเปลี่ยนแปลงโค้ด
**สร้างการทดสอบ**: เขียน unit tests, integration tests และ end-to-end tests ใหม่
**แก้ไขความล้มเหลว**: วิเคราะห์การทดสอบที่ล้มเหลวและแก้ไขปัญหา
**ตรวจสอบฟังก์ชันการทำงาน**: ตรวจสอบด้วยตนเองว่าการเปลี่ยนแปลงทำงานตามที่คาดหวัง

### 4. Build and Compile / การสร้างและคอมไพล์

- **Build projects**: Run build commands and compile code
- **Manage dependencies**: Install and update project dependencies using package managers (npm, pip, maven, etc.)
- **Fix build errors**: Identify and resolve compilation and build issues
- **Run linters**: Execute code quality tools and fix linting issues

**สร้างโปรเจกต์**: รันคำสั่งสร้างและคอมไพล์โค้ด
**จัดการ dependencies**: ติดตั้งและอัปเดต dependencies ของโปรเจกต์โดยใช้ตัวจัดการแพ็คเกจ (npm, pip, maven ฯลฯ)
**แก้ไขข้อผิดพลาดการสร้าง**: ระบุและแก้ไขปัญหาการคอมไพล์และการสร้าง
**รัน linters**: รันเครื่องมือตรวจสอบคุณภาพโค้ดและแก้ไขปัญหา linting

### 5. Git Operations / การใช้งาน Git

- **View repository status**: Check current state of the working directory
- **View changes**: See what files have been modified
- **View history**: Examine commit history and logs
- **Commit changes**: Stage and commit code changes (via report_progress tool)
- **Push changes**: Push commits to remote repository (via report_progress tool)

**ดูสถานะ repository**: ตรวจสอบสถานะปัจจุบันของไดเรกทอรีการทำงาน
**ดูการเปลี่ยนแปลง**: ดูว่าไฟล์ใดถูกแก้ไข
**ดูประวัติ**: ตรวจสอบประวัติ commit และ logs
**Commit การเปลี่ยนแปลง**: Stage และ commit การเปลี่ยนแปลงโค้ด (ผ่านเครื่องมือ report_progress)
**Push การเปลี่ยนแปลง**: Push commits ไปยัง remote repository (ผ่านเครื่องมือ report_progress)

### 6. GitHub Integration / การผสานรวมกับ GitHub

- **Search repositories**: Find GitHub repositories by name, description, or topics
- **Search code**: Search for code across GitHub repositories
- **View issues**: Read and analyze GitHub issues
- **View pull requests**: Examine pull request details, comments, and reviews
- **View workflows**: Check GitHub Actions workflows and their status
- **Analyze CI/CD failures**: Debug failing builds and tests in GitHub Actions

**ค้นหา repositories**: ค้นหา repositories ใน GitHub ตามชื่อ คำอธิบาย หรือหัวข้อ
**ค้นหาโค้ด**: ค้นหาโค้ดทั่วทั้ง repositories ใน GitHub
**ดู issues**: อ่านและวิเคราะห์ issues ใน GitHub
**ดู pull requests**: ตรวจสอบรายละเอียด pull request ความคิดเห็น และ reviews
**ดู workflows**: ตรวจสอบ workflows ของ GitHub Actions และสถานะของพวกเขา
**วิเคราะห์ความล้มเหลว CI/CD**: แก้ไขข้อบกพร่องในการสร้างและการทดสอบที่ล้มเหลวใน GitHub Actions

### 7. Security / ความปลอดภัย

- **Security scanning**: Check for vulnerabilities using CodeQL
- **Dependency security**: Verify dependencies against the GitHub Advisory Database
- **Fix vulnerabilities**: Address security issues discovered during scans
- **Code review**: Get automated code reviews to catch potential issues

**การสแกนความปลอดภัย**: ตรวจสอบช่องโหว่โดยใช้ CodeQL
**ความปลอดภัยของ dependency**: ตรวจสอบ dependencies กับฐานข้อมูล GitHub Advisory
**แก้ไขช่องโหว่**: จัดการกับปัญหาความปลอดภัยที่พบระหว่างการสแกน
**Code review**: รับ code reviews อัตโนมัติเพื่อจับปัญหาที่อาจเกิดขึ้น

### 8. Documentation / เอกสาร

- **Create documentation**: Write README files, API documentation, and user guides
- **Update documentation**: Keep documentation in sync with code changes
- **Generate comments**: Add helpful code comments where appropriate

**สร้างเอกสาร**: เขียนไฟล์ README เอกสาร API และคู่มือผู้ใช้
**อัปเดตเอกสาร**: ทำให้เอกสารสอดคล้องกับการเปลี่ยนแปลงโค้ด
**สร้างคอมเมนต์**: เพิ่มคอมเมนต์โค้ดที่เป็นประโยชน์ตามความเหมาะสม

### 9. Web Interaction / การโต้ตอบกับเว็บ

- **Browse websites**: Navigate to URLs and interact with web pages
- **Web search**: Search the internet for current information
- **Take screenshots**: Capture visual representations of web pages
- **Interact with web elements**: Click buttons, fill forms, and interact with web applications

**เรียกดูเว็บไซต์**: นำทางไป URLs และโต้ตอบกับหน้าเว็บ
**ค้นหาเว็บ**: ค้นหาอินเทอร์เน็ตสำหรับข้อมูลปัจจุบัน
**ถ่ายภาพหน้าจอ**: จับภาพการแสดงผลของหน้าเว็บ
**โต้ตอบกับองค์ประกอบเว็บ**: คลิกปุ่ม กรอกฟอร์ม และโต้ตอบกับแอปพลิเคชันเว็บ

### 10. Command Line Operations / การใช้งาน Command Line

- **Execute commands**: Run bash commands and scripts
- **Interactive sessions**: Work with interactive command-line tools
- **Long-running processes**: Manage async operations and background tasks
- **Environment management**: Install software and configure development environments

**รันคำสั่ง**: รันคำสั่ง bash และสคริปต์
**เซสชันแบบโต้ตอบ**: ทำงานกับเครื่องมือ command-line แบบโต้ตอบ
**กระบวนการที่ใช้เวลานาน**: จัดการงานแบบ async และงานพื้นหลัง
**การจัดการสภาพแวดล้อม**: ติดตั้งซอฟต์แวร์และกำหนดค่าสภาพแวดล้อมการพัฒนา

## Supported Programming Languages / ภาษาโปรแกรมที่รองรับ

Agents are familiar with multiple programming languages including:
Agents คุ้นเคยกับภาษาโปรแกรมหลายภาษา ได้แก่:

- JavaScript/TypeScript
- Python
- Java
- C/C++
- C#
- Go
- Rust
- Ruby
- PHP
- Swift
- Kotlin
- And many more / และอื่นๆ อีกมากมาย

## Key Principles / หลักการสำคัญ

### Minimal Changes / การเปลี่ยนแปลงที่น้อยที่สุด
Agents make the smallest possible changes to achieve the goal, avoiding unnecessary modifications.

Agents ทำการเปลี่ยนแปลงที่เล็กที่สุดเท่าที่เป็นไปได้เพื่อให้บรรลุเป้าหมาย หลีกเลี่ยงการแก้ไขที่ไม่จำเป็น

### Incremental Progress / ความคืบหน้าแบบค่อยเป็นค่อยไป
Changes are made incrementally with frequent validation and testing.

การเปลี่ยนแปลงทำแบบค่อยเป็นค่อยไปพร้อมการตรวจสอบและการทดสอบบ่อยๆ

### Quality Focus / มุ่งเน้นคุณภาพ
Agents prioritize code quality, security, and maintainability.

Agents ให้ความสำคัญกับคุณภาพโค้ด ความปลอดภัย และความสามารถในการบำรุงรักษา

### Validation / การตรวจสอบ
All changes are validated through linting, building, testing, and manual verification.

การเปลี่ยนแปลงทั้งหมดได้รับการตรวจสอบผ่าน linting, building, testing และการตรวจสอบด้วยตนเอง

## Limitations / ข้อจำกัด

While powerful, agents have some limitations:
แม้จะทรงพลัง agents ก็มีข้อจำกัดบางประการ:

- Cannot directly push commits or update PRs without using the report_progress tool
- Cannot access files in `.github/agents` directory
- Cannot fix merge conflicts directly (requires user intervention)
- Limited internet access (some domains may be blocked)
- Cannot share sensitive data with third-party systems
- Must use report_progress tool for Git operations

- ไม่สามารถ push commits หรืออัปเดต PRs โดยตรงโดยไม่ใช้เครื่องมือ report_progress
- ไม่สามารถเข้าถึงไฟล์ในไดเรกทอรี `.github/agents`
- ไม่สามารถแก้ไข merge conflicts โดยตรง (ต้องการการแทรกแซงจากผู้ใช้)
- การเข้าถึงอินเทอร์เน็ตจำกัด (บางโดเมนอาจถูกบล็อก)
- ไม่สามารถแชร์ข้อมูลที่ละเอียดอ่อนกับระบบของบุคคลที่สาม
- ต้องใช้เครื่องมือ report_progress สำหรับการใช้งาน Git

## Getting Help / การขอความช่วยเหลือ

Agents work best when given:
Agents ทำงานได้ดีที่สุดเมื่อได้รับ:

1. **Clear requirements**: Specific, detailed descriptions of what needs to be done
2. **Context**: Information about the project structure and conventions
3. **Feedback**: Corrections and guidance when the initial approach needs adjustment

1. **ความต้องการที่ชัดเจน**: คำอธิบายที่เฉพาะเจาะจงและละเอียดเกี่ยวกับสิ่งที่ต้องทำ
2. **บริบท**: ข้อมูลเกี่ยวกับโครงสร้างและแบบแผนของโปรเจกต์
3. **ข้อเสนอแนะ**: การแก้ไขและคำแนะนำเมื่อแนวทางเริ่มต้นต้องการการปรับเปลี่ยน

## Conclusion / สรุป

GitHub Copilot Agents are powerful assistants that can help with a wide range of software development tasks, from writing and editing code to testing, building, and deploying applications. They work best as collaborative partners, following your requirements while applying their expertise to deliver high-quality results.

GitHub Copilot Agents เป็นผู้ช่วยที่ทรงพลังที่สามารถช่วยในงานการพัฒนาซอฟต์แวร์ที่หลากหลาย ตั้งแต่การเขียนและแก้ไขโค้ดไปจนถึงการทดสอบ สร้าง และปรับใช้แอปพลิเคชัน พวกเขาทำงานได้ดีที่สุดในฐานะพันธมิตรที่ร่วมมือกัน ปฏิบัติตามความต้องการของคุณในขณะที่ใช้ความเชี่ยวชาญของพวกเขาเพื่อส่งมอบผลลัพธ์ที่มีคุณภาพสูง
