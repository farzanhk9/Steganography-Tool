from PIL import Image11

DELIMITER = "#####"

def to_binary(data):
    return ''.join(format(ord(i), '08b') for i in data)

def encode_image(image_path, secret_message, output_path):
    image = Image.open(image_path)
    binary_message = to_binary(secret_message + DELIMITER)
    pixels = image.load()

    data_index = 0
    width, height = image.size

    for y in range(height):
        for x in range(width):
            pixel = list(pixels[x, y])

            for i in range(3):  # RGB channels
                if data_index < len(binary_message):
                    pixel[i] = pixel[i] & ~1 | int(binary_message[data_index])
                    data_index += 1

            pixels[x, y] = tuple(pixel)

            if data_index >= len(binary_message):
                image.save(output_path)
                print("Message encoded successfully.")
                return

    print("Message too large for this image.")

def decode_image(image_path):
    image = Image.open(image_path)
    pixels = image.load()
    width, height = image.size

    binary_data = ""

    for y in range(height):
        for x in range(width):
            pixel = pixels[x, y]
            for i in range(3):
                binary_data += str(pixel[i] & 1)

    all_bytes = [binary_data[i:i+8] for i in range(0, len(binary_data), 8)]
    decoded_message = ""

    for byte in all_bytes:
        decoded_message += chr(int(byte, 2))
        if decoded_message.endswith(DELIMITER):
            print("Hidden message:")
            print(decoded_message[:-len(DELIMITER)])
            return

    print("No hidden message found.")

def main():
    print("1. Encode message")
    print("2. Decode message")

    choice = input("Choose option: ")

    if choice == "1":
        img = input("Input image path: ")
        msg = input("Secret message: ")
        out = input("Output image path: ")
        encode_image(img, msg, out)

    elif choice == "2":
        img = input("Image path: ")
        decode_image(img)

    else:
        print("Invalid choice.")

if __name__ == "__main__":
    main()
