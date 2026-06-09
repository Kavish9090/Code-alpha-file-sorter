# JPG File Organizer

## Overview

JPG File Organizer is a simple Python automation script that automatically moves all `.jpg` image files from a source folder to a destination folder. This project demonstrates the use of Python for file handling and task automation.

## Features

* Automatically detects JPG files.
* Creates a destination folder if it does not exist.
* Moves all JPG files to the destination folder.
* Displays the names of moved files.
* Easy to understand and modify.

## Technologies Used

* Python 3
* os module
* shutil module

## Project Structure

```text
project/
│
├── main.py
│
├── Downloads/
│   ├── wallpaper.jpg
│   ├── image1.jpg
│   ├── notes.txt
│
└── jpg_files/
```

## How It Works

1. The script scans the source folder.
2. It checks each file to determine whether it has a `.jpg` extension.
3. If a JPG file is found, it is moved to the destination folder.
4. If the destination folder does not exist, it is created automatically.

## Code

```python
import os
import shutil

source_folder = r"C:\Users\Lenovo\Downloads"
destination_folder = r"C:\Users\Lenovo\Downloads\jpg_files"

if not os.path.exists(destination_folder):
    os.makedirs(destination_folder)

for file_name in os.listdir(source_folder):

    if file_name.lower().endswith(".jpg"):

        source_path = os.path.join(source_folder, file_name)
        destination_path = os.path.join(destination_folder, file_name)

        shutil.move(source_path, destination_path)

        print(f"Moved: {file_name}")

print("\nAll JPG files moved successfully!")
```

## Sample Output

```text
Moved: wallpaper.jpg
Moved: image1.jpg

All JPG files moved successfully!
```

## Learning Outcomes

* Understanding Python file handling.
* Working with directories using the os module.
* Moving files using the shutil module.
* Automating repetitive tasks with Python.

## Future Enhancements

* Support additional file formats such as PNG and JPEG.
* Organize files into multiple categories.
* Add a graphical user interface (GUI).
* Allow users to select folders dynamically.

## Author

Kavish Goyal
