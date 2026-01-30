# Steps to make nano usable in Ubuntu Core

## **Overview of the Workaround**

Because `nano-strict` is confined to your home directory (`~`), it cannot directly edit files elsewhere on the system. To work around this limitation, we create a wrapper script that:

1. **Copies** the target file from its restricted location to your home directory.
2. **Opens** the temporary copy in `nano-strict` for editing.
3. **Writes** the modified file back to its original location using `sudo`.
4. **Cleans up** by deleting the temporary file.

## **Prerequisites**

Ensure the `nano-strict` snap is installed and you have access to a terminal:

Via snap install :

```bash
sudo snap install nano-strict
```

Via Snap Download (if the install method fails) :

```bash
#download the snap 
sudo snap download nano-strict
#acknoledge the snap 
sudo snap ack nano-strict_*.assert   #replace with correct revision 
#install the snap
sudo snap install nano-strict_*.snap 
```

## **Step-by-Step Guide**

### **1. Create the Wrapper Script (`~/nano.sh`)**

This script handles the file management logic.

Use `nano-strict` to create the file:

```bash
nano-strict ~/nano.sh
```

Paste the following content into the editor:

```bash
#!/bin/bash

# Check for argument
if [ "$#" -ne 1 ]; then
    echo "Usage: $0 <full_path_to_file>"
    exit 1
fi

TARGET_FILE="$1"
# Extract the extension to help nano with syntax highlighting
EXTENSION="${TARGET_FILE##*.}"

# Create a secure temporary file with the correct suffix in the user's home directory
TEMP_FILE=$(mktemp --suffix=."$EXTENSION" ~/snap_edit.XXXXXX)

echo "Copying $TARGET_FILE to temporary file $TEMP_FILE..."
cp "$TARGET_FILE" "$TEMP_FILE"

echo "Opening $TEMP_FILE in nano-strict."
# nano-strict uses correct syntax highlighting now
nano-strict "$TEMP_FILE"

echo "Copying changes back to original file..."
# This step requires sudo access to write to restricted locations
sudo cp "$TEMP_FILE" "$TARGET_FILE"

echo "Cleaning up temporary file..."
rm "$TEMP_FILE"

echo "Done."
```

> Note: you can remove the echo part if you need clean out like the og nano
> 

Save the file (`Ctrl + O`) and exit (`Ctrl + X`).

### **2. Make the Script Executable**

You must give the script permission to run as a program:

```bash
chmod +x ~/nano.sh
```

### **3. Create the `snano` Alias**

This alias provides the convenient, short command `snano` to launch your script easily from any location:

1. **Open your shell configuration file** (usually `~/.bashrc`):
    
    ```bash
    nano-strict ~/.bashrc
    ```
    
2. **Add this line** to the bottom of the file:
    
    ```bash
    alias snano='~/nano.sh'
    ```
    
3. **Save and exit** the editor.

### **4. Apply the Changes**

Reload your shell configuration so the new alias is recognized immediately:

```bash
source ~/.bashrc
```

## **How to Use `snano`**

You can now use `snano` followed by the full path of any file you need to edit, even system files:

```bash
snano /var/common/config/config.yaml
snano /etc/hosts
```

When the script runs the final copy step (`sudo cp`), you will be may prompted for your password.

## **Important Caveats**

- **`sudo` Requirement:** The final write-back step *must* use `sudo`. This is the only way to modify system files that your regular user account cannot usually touch.
- **Temporary Files:** A temporary file is briefly stored in your home directory while you are editing. The script cleans it up automatically upon completion.
- **No Simultaneous Edits:** Do not try to edit the same file with `snano` in two different terminal windows simultaneously, as you might run into conflicts with the temporary file or overwrite changes.