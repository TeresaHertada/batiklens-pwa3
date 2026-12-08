Letakkan model hasil Colab dengan nama tepat:

batiklens_web_uint8.tflite

Model untuk PWA harus memiliki input uint8 [1,224,224,3].
Jangan memakai langsung batiklens_mobilenetv2_float16.tflite yang inputnya float32 tanpa metadata.
Gunakan notebook colab/BatikLens_Export_Web_Model.ipynb untuk membuat model web.
