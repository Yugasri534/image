1. Importing modules
import os
from PIL import Image


os → helps with file and folder handling.

PIL.Image → (from Pillow library) used to open, edit, and save images.

2. Input and output paths
input_image = r"C:\Users\roshi\Downloads\rose.jpeg"
output_folder = r"C:\Users\roshi\Downloads\resized_images"


input_image → the original image file you want to resize.

output_folder → a new folder where the resized image will be saved.

3. Desired size
output_size = (800, 400)


Defines the new dimensions (width = 800 px, height = 400 px).

This resizes the image to exactly these dimensions.

4. Create output folder if it doesn’t exist
if not os.path.exists(output_folder):
    os.makedirs(output_folder)


Checks if the folder resized_images exists.

If not, it creates the folder → avoids errors when saving.

5. Open and resize the image
img = Image.open(input_image)
resized_img = img.resize(output_size)


Image.open() → loads the original image.

.resize() → changes its dimensions to (800, 400).

6. Save the resized image
output_path = os.path.join(output_folder, "rose_resized.jpeg")
resized_img.save(output_path)


Builds a full file path inside the new folder.

Saves the resized image as "rose_resized.jpeg".

7. Confirmation message
print(f"Resized image saved at: {output_path}")


Prints where the resized image was saved → useful for verifying success.
