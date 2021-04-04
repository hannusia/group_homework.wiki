Поле виявлення текстових емоцій все ще є досить новим і, звісно, у порівнянні, не надто сильно дослідженим. Тим не менш, існує досить велика кількість датасетів (зазвичай англійською), на основі яких можна створити власну систему для розпізнавання емоційності тексту.
Слід зазначити, що існує кілька теорій емоцій психології. Звідси, існують різні способи моделювання / представлення емоцій в обчислювальній техніці. У більшості випадків "емоція" стосується таких явищ, як гнів, страх або радість. Інші теорії стверджують, що всі емоції можуть бути представлені в багатовимірному просторі (тому їх існує нескінченна кількість). З очевидних причин, ми схиляємось до теорії з обмеженою кількістю “найсильніших” емоцій, тому використовуємо відповідні датасети.

### Було обрано декілька, що підходять найбільше:

* [Tweet Emotion Intensity Dataset](http://saifmohammad.com/WebPages/EmotionIntensity-SharedTask.html) -  навчальні та тестові набори даних передбачені для чотирьох емоцій: радості, смутку, страху та гніву. Наприклад, у наборі даних для навчання гніву є твіти разом із реальною оцінкою від 0 до 1, що вказує на ступінь гніву, який відчуває мовець. Дані тесту включають лише текст твіту.

* [EmoBank](https://github.com/JULIELab/EmoBank) - широкомасштабний текстовий корпус, вручну анотований емоціями, згідно з психологічною схемою Valence-Arousal-Dominance. Він був побудований у лабораторії JULIE, Університет Єни, і детально описаний у роботах з EACL 2017 та LAW 2017.

* [The Valence and Arousal Facebook Posts](https://wwbp.org/papers/va16wassa.pdf) - це датасет відображає валентність (Valence) та збудження (Arousal), що визначає позицію кожного поста на циркумплексній моделі афекту, добре налагодженій системі для опису емоційних станів.

Для роботи з текстом, написаним українською мовою, за відсутності відповідних датасетів, було прийнято рішення скористатися [Microsoft Translator Text API](https://rapidapi.com/microsoft-azure-org-microsoft-cognitive-services/api/microsoft-translator-text/details), за допомогою якого текст буде перекладатися з української на англійську для подальшої роботи з ним. Вибір саме Microsoft Translator Text грунтувався на сприятливих умовах використання.

Приклад використання мовою програмування Python:

```python
import requests

url = "https://microsoft-translator-text.p.rapidapi.com/BreakSentence"

querystring = {"api-version":"3.0","Language":"Ukrainian"}

payload = "[\r
    {\r
        \"Text\": \"How are you? I am fine. What did you do today?\"\r
    }\r
]"
headers = {
    'content-type': "application/json",
    'x-rapidapi-key': "YOUR KEY",
    'x-rapidapi-host': "microsoft-translator-text.p.rapidapi.com"
    }

response = requests.request("POST", url, data=payload, headers=headers, params=querystring)

print(response.text)
```



Для безпосередньої роботи користувача із застосунком нам знадобляться допоміжні API різних соціальних мереж та інших сервісів,

зокрема:

* [Instagram API](https://www.instagram.com/developer/), що дозволить аналізувати пости/коментарі у соціальній мережі Instagram. Використовувати API ми будемо із допомогою [Python wrapper for Instagram](https://github.com/Instagram/python-instagram).

Приклад використання:

```python
from instagram.client import InstagramAPI

access_token = "YOUR_ACCESS_TOKEN"
client_secret = "YOUR_CLIENT_SECRET"
api = InstagramAPI(access_token=access_token, client_secret=client_secret)
recent_media, next_ = api.user_recent_media(user_id="userid", count=10)
for media in recent_media:
   print media.caption.text
```

* [Twitter API](https://developer.twitter.com/en/docs/tools-and-libraries), що дозволить аналізувати пости/коментарі у соціальній мережі Twitter. Використовувати API ми будемо із допомогою [Python wrapper Tweepy](https://github.com/tweepy/tweepy).

Приклад використання:

```python
import tweepy

consumer_key=""
consumer_secret=""
access_token=""
access_token_secret=""

auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)

api = tweepy.API(auth)

print(api.me().name)
```


* [YouTube API](https://developers.google.com/youtube/), що дозволить аналізувати коментарі із сервісу YouTube. Використовувати API ми будемо із допомогою [Python wrapper for YouTube](https://pypi.org/project/youtube-easy-api/).

Приклад використання:

```python
from youtube_easy_api.easy_wrapper import *

easy_wrapper = YoutubeEasyWrapper()
easy_wrapper.initialize(api_key=API_KEY)
metadata = easy_wrapper.get_metadata(video_id=VIDEO_ID)

print(metadata[comments][0])
```






