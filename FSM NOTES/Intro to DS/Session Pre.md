## Preliminary Lit Review
[[Self-learning course - Working with Windows and macOS (1).pdf]]

- The material details the fundamental structure of **file systems**, comparing how **Windows** and **macOS** manage data through hierarchical directory trees and distinct path conventions. 
- It clarifies the differences between **text and binary files**, while providing critical advice on **file naming** and the proper extraction of **ZIP archives** to ensure software compatibility.
- Furthermore, the source introduces the **console** as a powerful text-based alternative to graphical interfaces, explaining how command-line tools enable more efficient and automated system interaction. Finally, practical exercises and an overview of **internet protocols** like HTTPS help learners bridge the gap between basic computer use and professional technical practice.

### 1. Structure of the doc 
- **Preface**
- **1. Files, paths and folders**
    - 1.1 What is a file system?
    - 1.2 Organisation of file systems
    - 1.3 Paths in file systems
    - 1.4 Files
    - 1.5 ZIP files
    - 1.6 Tools for file management
        - 1.6.1 Windows Explorer
        - 1.6.2 Finder (macOS)
    - _Exercises (Tasks 1 to 8)_
- **2. The Console**
    - 2.1 Windows
    - 2.2 macOS
    - _Exercises (Tasks 1 to 5)_
- **3 Internet**
- **4 Required Software for the Course "Introduction to Programming" in the 1st Semester**
    - 4.1 Excel
    - 4.2 Python



### 2. FILES, PATHS & FOLDERS
#### 2.1 File System 
- A file **system** is a system that is for organizing, storing and locating files. It is made of : Directories (folders) + Files + Metadata of the files. 
- A file contains data. 
- Windows uses NTFS (New Technology File System), macOS uses APFS (Apple Filing System) while pen-drives use exFAT or FAT32. 
	- NTFS supports large files, user-level access rights, and encryption. It is very robust and designed for security and stability
	- exFAT or FAT32 are used under Windows rather than NTFS, since these are compatible with many other device types, such as smart TVs and cameras.

### 2.2 Structuring of Win vs Mac
Structured as a **hierarchical directory tree**. At the very top is the **root directory**, from which subdirectories branch out. 
- A drive is at the very top of a directory tree. It is the root and starts the hierarchy. Usually is letter with \\. For example - C:\. 
Windows commonly gives each mounted volume its own drive letter. So it can be centralized or even de-centralized. 
- ```
C:\   → Windows volume
D:\   → another volume
E:\   → USB drive
```
- However for Mac's APFS, its just the slash that mounts the entire volume. 
macOS doesn't normally use drive letters. Instead, volumes are mounted somewhere in a single filesystem hierarchy:

```
/
├── System/
├── Users/
├── Applications/
├── Volumes/
│   ├── ExternalDrive/
│   └── Backup/
```

### 2.2 Paths
- Route descriptions to identify a file. 
- Two types: Absolute and Relative Paths
	- Absolute paths is straightforward: starts with C:\ and its the entire hierarchical directories seperated by a \. Unambiguous.
	- Relative Paths on the other hand, are shortened paths, start with either a . or .. 
	- Suppose in a CMD we are working with a folder and we wish to retrieve the file of another "adjacent" branch so we go all around from our **working folder** to the target file as seen below. In the pic for relative paths 1st we try locating Max text file from the Max working folder in CMD. Since its the same root, we use only one dot . But for anna we must go around as our working folder is max, so two dots .. 
	- With the two dots, you can only go back one step to the parent folder and then to the adjacent branch, but if your file is somewhere outside the parent directory itself i.e. in this case outside of the "users" folder, u cannot locate it.
	- Also the two dots only allows you to go **one** step back, so if your working folder is somewhere deeper in the parent folder, you cannot locate other adjacent files.![[Pasted image 20260831171142.png]]
- 
### 2.3 File Types 
#### zip files
- always must be unzipped. 
- Excel docs can be accessed by excel but any file cannot be accessed via python, from a zipped file. 



### 2.4 Naming Conventions 
1. **Do not use spaces:** Spaces break scripts and command lines. Use underscores (`My_File`) or camel case (`MyFile`).
2. **Use only simple characters:** Stick to `a-z`, `0-9`, `_`, and `-`. Avoid special characters (`&`, `%`, `$`, `!`) and umlauts (`ä`, `ö`, `ü`, `ß`).
3. **Case Sensitivity (Mac only):** macOS is case-sensitive (meaning `My_File` and `my_file` are treated as two different files in the same folder), whereas Windows is case-insensitive (and will not let them exist together)

### 2.5 Commands 
dir /s /b /ad  - Locating a Folder 



## Session 1: MoM
- Purpose of learning programming: to know what options to use and when to use for highest efficiency and debugging while working with AI. 
- (Went through the whole prelim doc)
- The commands are vv imp
- Just do the tasks


### Limitations of LLMs
- Data to ML Algorithms 
- Processing Chain of an LLM (including transformer, tokenization, embeddings, add token positions to the embeddings) (To be learnt) 

- How do Hallucinations Occur ?
	 An LLM can never generate something that is "true" but more of something that is plausible. So when it is asked about something that is rare, contradictory or requires knowledge that was unevenly distributed. 

- Selected Examples of Weaknesses of LLMs
	1. LLMs cannot know the limits of its own system, as its trained to come across as competent and helpful as possible even though something is beyond its capabilities. 
	2. For Image recognitions, higher the pixels of the image prompt, lesser the inferences of AI thus the easier it is for the LLM to read the image. 
	3. When there is no real knowledge, all it does find the most plausible answer. LLM always presents explanations with such confidence regardless of whether I know they are factually correct. 

