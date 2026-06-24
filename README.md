# FileTool - Command Line File Utility (Java) 

FileTool is a command line program written in Java. The program help users to perform essential file system operations, including listing directories, copying files and directories, moving files, deleting files or directories, and renaming files.  
The tool is implemented using the `java.nio.file` package for robust, modern, and cross-platform file handling.



## 📌 How to Compile and Run the Tool

### **1. Compile**
Make sure you are inside the project folder containing `FileTool.java`, then run:

```bash
javac FileTool.java
```
this will generate the required .class files.

### **2. Run** 
Use the java command followed by the desired operation:
```bash
java FileTool <command> <arguments>
```
Examples for each command are provided below.

## Supported Commands
### **1.help**
Displays a list of all supported commands.
```bash
java FileTool help
```
### **2.list "\<directory_path\>"**
Lists all files and folders inside the specified directory.
**Syntax:**
```bash
java FileTool list "<directory_path>"
```
### **3.copy "\<source\>" "\<destination\>"**
Copies a file or directory contents into an existing destination directory.
**Syntax:**
```bash
java FileTool copy "<source_path>" "<destination_path>"
```
### **4.move "\<source\>" "\<destination\>"**
Moves a file into an existing destination directory.
**Syntax:**
```bash
java FileTool move "<source_path>" "<destination_path>"
```
*Note: The tool does not support moving directories.*

### **5.delete "\<path\>"**
Deletes a file or an empty directory.
**Syntax:**
``` bash
java FileTool delete "<path>"
```
*Notes:
Directories must be empty before deletion.
Otherwise, an error message is displayed.*

### **6.rename "<old_name>" "<new_name>"**
Renames a file located in the same directory.
**Syntax:**
```bash
java FileTool rename "<old_path>" "<new_name>"
```
*Notes:
Name must not contain path separators.
Illegal characters will trigger an error.*



## Examples of Successful Command Usage 
### **Help**
```bash
java FileTool help
```
Output:
```bush
Available Commands:
help                                 - Show this help message
list "<directory_path>"              - List all files and folders in the given directory       
copy "<source>" "<destination>"      - Copy a file from source path to destination path        
move "<source>" "<destination>"      - Move a file from source path to destination path        
delete "<path>"                      - Delete the specified file or directory
rename "<old_name>" "<new_name>"     - Rename the specified file or directory
```
### **List Directory**
#### **Example 1**
```bash
java FileTool list .
```
Output:
```bash
.git
.gitignore
empty
FileTool.class
FileTool.java
folder name with space
list-test
no-access-test
```
#### **Example 2**
```bash
java FileTool list .\empty\
```
Output:
```bash
ERROR: The directory is empty.
```

### **Copy File**
#### **Example 1**
```bash
java FileTool copy "C:\Users\Lama\Desktop\plain.txt" "C:\Users\Lama\Documents\TestFolder\”
```
Output:
```bash
File copied successfully plain.txt
```
#### **Example 2**
```bash
java FileTool copy "C:\Users\Lama\Desktop\banana.txt" "C:\Users\Lama\Documents\TestFolder\"  
```
Output:
```bash
ERROR: the target source path doesn't exist
```

### **Move File**
#### **Example 1**
```bash
java FileTool move "C:\Users\Lama\Desktop\Doc1.docx" "C:\Users\Lama\Documents\TestFolder\”
```
Output:
```bash
File moved successfully Doc1.docx
```
#### **Example 2**
```bash
java FileTool move "C:\Users\Lama\Desktop\Collection\logo.png" "C:\Users\Lama\Documents\TestFolder\”
```
Output:
```bash
Another file exists with the same name as C:\Users\Lama\Documents\TestFolder\logo.png.
Are you sure you want to replace it? (Yes/No) y
File moved successfully logo.png
```


### **Delete File**
#### **Example 1**
```bash
 java filetool.FileTool delete "C:\Users\Asus\Desktop\testing\secure.txt"
```
Output:
```bash
File or directory deleted successfully.
```
#### **Example 2**
```bash 
java filetool.FileTool delete "C:\Users\Asus\Desktop\testing\nonEmptyFolder"
```
Output:
```bash
Error: directory is not empty
```


### **Rename File**
#### **Example 1**
```bash
java filetool.FileTool rename "C:\Users\Asus\Desktop\testing\fileTest.docx" existingFile.docx
```
Output:
```bash
Error: a file with the new name already exists.
```
#### **Example 2**
```bash
java filetool.FileTool rename "C:\Users\Asus\Desktop\testing\fileTest.docx" finalTest.docx
```
Output:
```bash
File renamed successfully.
```

## 🗂️ Team Members & Roles

| Name | Student ID | Role |
|------|------------|------|
| Lama Alowaydhi | 4454921 | Team Leader — responsible for developing the copy and move commands |
| Haneen Alharbi | 4453297 | Developer — responsible for implementing the list and help commands |
| Shouq Aljohani | 4453834 | Developer — responsible for implementing the rename and delete commands |
| Layan Alabodui | 4454418 | Testing & Main Handler — responsible for testing all methods to identify uncovered cases, and managing the main command parser |