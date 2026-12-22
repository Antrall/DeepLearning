ДЗ4. VAE с авторегрессионным декодером

Выберите один ноутбук.
hw4_cv.ipynb. Дорисуйте нижнюю половину рукописной цифры.
hw4_nlp.ipynb. Продолжите фрагмент пьесы по первым 12 символам.

В обоих вариантах 20 баллов за основную часть и до 4 за бонусы. Подробные условия и тесты внутри ноутбука.

Как запустить
Распакуйте архив. Откройте нужный ноутбук в Jupyter или загрузите его в Colab. В Colab можно сразу выбрать GPU. С интернетом ноутбук сам скачает данные, если их нет рядом. Для запуска без сети оставьте папку data рядом с ноутбуком. Для CV нужен digits.csv.gz, для NLP нужен shakespeare.txt.

Для локального запуска в окружении с Python 3.11 или 3.12 выполните команду
python -m pip install -r requirements.txt
Затем запустите jupyter lab из папки с ноутбуком.

Работайте сверху вниз. NotImplementedError отмечает место, где нужно дописать функцию. Начните с shift. На маленькой выборке проверьте, что проходят тесты и обучение доходит до конца.

Что сдавать
Переключите FAST_MODE на False. Перезапустите ядро, выполните все ячейки и сохраните ноутбук с результатами. В PR в своем репозитории приложите этот ноутбук и папку artifacts. Второй вариант, веса и исходные данные прикладывать не нужно.

Данные
CV. E. Alpaydin, C. Kaynak. Optical Recognition of Handwritten Digits, UCI, CC BY 4.0. Используем копию тестовой части из scikit-learn. Разбиение на train и val делаем заново внутри этой части.
https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits
https://creativecommons.org/licenses/by/4.0/

NLP. William Shakespeare, фрагменты пьес. Файл Tiny Shakespeare из проекта char-rnn Андрея Карпатого.
https://github.com/karpathy/char-rnn/tree/master/data/tinyshakespeare
