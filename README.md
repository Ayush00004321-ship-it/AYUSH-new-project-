# AYUSH-new-project-
New learning python 
QR Code Generator
import qrcode

data = "https://www.github.com/aapka-username"

img = qrcode.make(data)

img.save("my_qr.png")

print("QR cord")
QR Code (Custom Colors)
import qrcode

qr = qrcode.QRCode(
    version=1,
    error_correction=qrcode.constants.ERROR_CORRECT_L,
    box_size=10,
    border=4,
)

qr.add_data("https://www.google.com")
qr.make(fit=True)

img = qr.make_image(fill_color="blue", back_color="white")

img.save("custom_qr.png")
