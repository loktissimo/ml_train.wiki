## Установка ПО

### ОС: Linux Ubuntu 18.04

### Установка tensorflow

https://losst.ru/ustanovka-tensorflow-v-ubuntu-18-04

Обновляемся
```
 sudo apt update
 sudo apt upgrade -y
```

Устанавливаем python3 и venv
```
 sudo apt install python3
 sudo apt install python3-pip
 sudo apt install python3-venv
```

Необходимо создать виртуальную среду Python с именем tenorflow_env. Для этого введите следующую команду:
```
mkdir tensorflow_env
cd tensorflow_env
python3 -m venv my_tensorflow
```
Эта команда создаст новый каталог my_tensorflow. В нем будут все пакеты, которые вы устанавливаете, пока активирована среда Python.

Теперь нужно активировать виртуальную среду. Иначе мы не сможем ее использовать:
```
pip3 install --upgrade tensorflow
```

Для проверки правильности установки и выведения в терминал версии TensorFlow, просто запустите следующую команду:
```
python -c 'import tensorflow as tf; print(tf.__version__)'
```

Установка с поддержкой GPU (может быть без GPU и не надо было ставить вовсе...):
```
pip3 install tensorflow-gpu
```

Результат:
```
Successfully installed tensorflow-gpu-1.14.0
```

Проверка окружения в python3 >>>:
```
import tensorflow as tf
print("Tensorflow version: " + tf.__version__)

import tensorflow.keras as keras
print("Keras version: " + keras.__version__)

# GPU test
tf.test.gpu_device_name()
```