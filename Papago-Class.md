```js
const { Papago } = require("papago-translate");
const client = new Papago();
```

# Table of Content
- [STATIC] [validateLanguageCode](#validateLanguageCode)
- [STATIC] [getSupportedLanguageCodes](#getSupportedLanguageCodes)
- [detectLanguage](#detectLanguage)
- [translate](#translate)
- [define](#define)

Note: Please avoid using `auto` as value for the parameter `from` at any cost since it sends one additional request every time. Only use when you absolutely don't know what is the language of the source text.

## `validateLanguageCode`
Parameters  
- `code`: String ~ The code you want to validate e.g. `en`, `ko`

Result (**Object**):
- `error`: Boolean ~ Whether there was any error or not.
- [Optional] `message`: String ~ If `error` is true, this will contain the error message.
- `result`: Boolean ~ Whether the given language is supported by Naver Papago Translator or not.

Description:
- This is a static method for validating a language code. It is used to check whether the given language is supported by Naver Papago Translator or not.

Examples:
```js
Papago.validateLanguageCode("en");
// -> { error: false, result: true }
Papago.validateLanguageCode("tr");
// -> { error: false, result: false }
```
Responses Example:
```js
{
  error: false,
  result: true
}
```

## `getSupportedLanguageCodes`
Result (**Object**):
- `error`: Boolean ~ Whether there was any error or not. This is always `false` for this function.
- `result`: Object
- - `array`: Array ~ List of all the languages code in array.
- - `object`: Object ~ List of all the languages code in object.

Description:
- This is a static method for getting all the languages code.

Examples:
```js
Papago.getSupportedLanguageCodes();
// -> { error: false, result: { array: ["ar", "en", "fa", ...], object: { ... } } }
```
Responses Example:
```js
{
    error: false,
    result: {
        array: ["ar", "en", "fa", "fr", "de", "hi", "id", "it", "ja", "ko", "mm", "pt", "ru", "es", "th", "vi", "zh-CN", "zh-TW"],
        object: {
            ar: 'ar',
            en: 'en',
            fa: 'fa',
            fr: 'fr',
            de: 'de',
            hi: 'hi',
            id: 'id',
            it: 'it',
            ja: 'ja',
            ko: 'ko',
            my: 'mm',
            pt: 'pt',
            ru: 'ru',
            es: 'es',
            th: 'th',
            vi: 'vi',
            'zh-CN': 'zh-CN',
            'zh-TW': 'zh-TW'
        }
    }
}
```

## `detectLanguage`
Parameters  
- `text`: String ~ The text you want to detect or get the language of.

Result (**Object**):
- `error`: Boolean ~ Whether there was any error or not.
- [Optional] `message`: String ~ If `error` is true, this will contain the error message.
- `result`: Boolean ~ The language code of `text` e.g. `en`, `ko`
- `valid`: Boolean ~ Whether the Naver Papago Translator supports the `result` (or language code of `text`).

Description:
- This is a method for detecting the language code of some text easily.

Examples:
```js
client.detectLanguage("I speak Japanese.")
.then(console.log).catch(console.error);
// -> { error: false, result: "en", valid: true }
client.detectLanguage("빈민가에 사는 쓸모없는 골칫덩이, 그라티아.")
.then(console.log).catch(console.error);
// -> { error: false, result: "ko", valid: true }
```
Responses Example:
```js
{
  error: false,
  result: "en",
  valid: true
}
```

## `translate`
Parameters  
- `from`: String (Default = `"auto"`) ~ The language of the source or original text. If set to `auto`, the package will use `detectLanguage()` to get the text's language. Avoid using `auto` at any cost since it sends one additional request every time.
- `to`: String (Default = `"en"`) ~ The language you want to translate to.
- `honorific`: Boolean (Default = `false`) ~ Whether the translation should be honorific or not.
- `locale`: String (Default = `"en"`) ~ The locale of the request and response data.
- `raw_response`: Boolean (Default = `false`) ~ Whether the response data should be raw or not. You should only enable `raw_response` if you don't want all the additional processing or some other valid reason (e.g. some property not being present in parsed response).
- `text`: String ~ The text you want to get the translation of.  

Result (**Object**):  
- `error`: Boolean ~ Whether there was any error or not.
- [Optional] `message`: String ~ If `error` is true, this will contain the error message.
- `result`: Object ~ The actual result of the translation.

Description:
- This is a method for translating some text from one language to another.

Examples:
```js
client.translate({
  text: "빈민가에 사는 쓸모없는 골칫덩이, 그라티아."
}).then(console.log).catch(console.error);
// -> { error: false, result: {...} }
client.translate({
  from: "en",
  to: "ko",
  text: "Gratia, a useless nuisance living in a slum."
}).then(console.log).catch(console.error);
// -> { error: false, result: {...} }
```
Responses Example:
```js
{
    error: false,
    result: {
        "engine_type": "N2MT",
        "source_language": "ko",
        "target_language": "en",
        "translation": "Gratia, a useless nuisance living in a slum.",
        "transliteration": [{
                "token": "빈민가에",
                "phoneme": "binmingae"
            },
            {
                "token": "사는",
                "phoneme": "saneun"
            },
            {
                "token": "쓸모없는",
                "phoneme": "sseulmoomneun"
            }
        ],
        "source_words_details": [{
                "entry": "없다",
                "subEntry": null,
                "matchType": "term:or",
                "hanjaEntry": null,
                "phoneticSigns": null,
                "pos": [{
                    "type": null,
                    "meanings": [{
                            "meaning": "(존재하지 않는다) be not in[on], do not exist, there is[are] no[not]",
                            "examples": [],
                            "originalMeaning": "(존재하지 않는다) be not in[on], do not exist, there is[are] no[not]"
                        },
                        {
                            "meaning": "(소유하지 않다) have no, do not have, be without.",
                            "examples": [],
                            "originalMeaning": "(소유하지 않다) have no, do not have, be without."
                        },
                        {
                            "meaning": "(생기지 않다) there is[are] no[not], have no, do not happen",
                            "examples": [],
                            "originalMeaning": "(생기지 않다) there is[are] no[not], have no, do not happen"
                        }
                    ]
                }],
                "source": "ET-house Neungyule Korean-English Dictionary",
                "url": "https://en.dict.naver.com/#/entry/koen/75808ffc43bd4bb2b8d5bf9f96e53a8c",
                "mUrl": "https://en.dict.naver.com/#/entry/koen/75808ffc43bd4bb2b8d5bf9f96e53a8c",
                "expDicTypeForm": "단어",
                "locale": "en",
                "gdid": "249fb94662c2eb1377b21312e9b67542"
            },
            {
                "entry": "사다",
                "subEntry": null,
                "matchType": "term:or",
                "hanjaEntry": null,
                "phoneticSigns": null,
                "pos": [{
                    "type": null,
                    "meanings": [{
                            "meaning": "(돈을 주고) buy, get, (formal) purchase",
                            "examples": [],
                            "originalMeaning": "(돈을 주고) buy, get, (formal) purchase"
                        },
                        {
                            "meaning": "(미움·환심·부러움 등을)",
                            "examples": [],
                            "originalMeaning": "(미움·환심·부러움 등을)"
                        },
                        {
                            "meaning": "(태도·가치 등을 인정하다) praise, value, recognize, acknowledge",
                            "examples": [],
                            "originalMeaning": "(태도·가치 등을 인정하다) praise, value, recognize, acknowledge"
                        }
                    ]
                }],
                "source": "ET-house Neungyule Korean-English Dictionary",
                "url": "https://en.dict.naver.com/#/entry/koen/3a1a1ae0d1e74b83a16766312e588951",
                "mUrl": "https://en.dict.naver.com/#/entry/koen/3a1a1ae0d1e74b83a16766312e588951",
                "expDicTypeForm": "단어",
                "locale": "en",
                "gdid": "fad023ecbf900db4705bfeb63280316f"
            }
        ],
        "target_words_details": [{
                "entry": "useless",
                "subEntry": null,
                "matchType": "term:or",
                "hanjaEntry": null,
                "phoneticSigns": [{
                    "type": "미국∙영국",
                    "sign": "ˈjuːsləs"
                }],
                "pos": [{
                    "type": "ADJ.",
                    "meanings": [{
                            "meaning": "쓸모없는, 무용한 ((to, for)); 무익한, 헛된, 무능한 ((to do, doing))",
                            "examples": [],
                            "originalMeaning": "쓸모없는, 무용한 ((to, for)); 무익한, 헛된, 무능한 ((to do, doing))"
                        },
                        {
                            "meaning": "<몸이> 편치 않은, 기운 없는",
                            "examples": [],
                            "originalMeaning": "<몸이> 편치 않은, 기운 없는"
                        }
                    ]
                }],
                "source": "Dong-a's Prime English-Korean Dictionary",
                "url": "https://en.dict.naver.com/#/entry/enko/34a7614295424950893ba4b7ff2c3f5c",
                "mUrl": "https://en.dict.naver.com/#/entry/enko/34a7614295424950893ba4b7ff2c3f5c",
                "expDicTypeForm": "단어",
                "locale": "en",
                "gdid": "e3c691871d10f961d49b31391cd1e8f4"
            },
            {
                "entry": "nuisance",
                "subEntry": null,
                "matchType": "term:or",
                "hanjaEntry": null,
                "phoneticSigns": [{
                    "type": "미국식",
                    "sign": "│nuːsns"
                }],
                "pos": [{
                    "type": "Noun",
                    "meanings": [{
                            "meaning": "폐, 성가심, 귀찮음",
                            "examples": [],
                            "originalMeaning": "폐, 성가심, 귀찮음"
                        },
                        {
                            "meaning": "[종종 <b>a</b> ~] 불쾌한[성가신, 귀찮은] 사람[물건, 존재]",
                            "examples": [],
                            "originalMeaning": "[종종 <b>a</b> ~] 불쾌한[성가신, 귀찮은] 사람[물건, 존재]"
                        },
                        {
                            "meaning": "(불법) 방해",
                            "examples": [],
                            "originalMeaning": "(불법) 방해"
                        }
                    ]
                }],
                "source": "Dong-a's Prime English-Korean Dictionary",
                "url": "https://en.dict.naver.com/#/entry/enko/a9e55923d6df4e599e6f592419917aad",
                "mUrl": "https://en.dict.naver.com/#/entry/enko/a9e55923d6df4e599e6f592419917aad",
                "expDicTypeForm": "단어",
                "locale": "en",
                "gdid": "023f9520b172d1927aee8dbdd8ec434e"
            }
        ],
        "language_detections": [{
                "lang": "ko",
                "prob": 1
            },
            {
                "lang": "ja",
                "prob": 0
            },
            {
                "lang": "ru",
                "prob": 0
            },
            {
                "lang": "th",
                "prob": 0
            }
        ]
    }
}
```

## `define`
Parameters  
- `from`: String (Default = `"auto"`) ~ The language of the source or original text. If set to `auto`, the package will use `detectLanguage()` to get the text's language. Avoid using `auto` at any cost since it sends one additional request every time.
- `to`: String (Default = `"en"`) ~ The language of the target text. If your `from` language is `en`, set this to `ko` then or if your `from` language is `ko`, set this to `en` then.
- `locale`: String (Default = `"en"`) ~ The locale of the request and response data.
- `raw_response`: Boolean (Default = `false`) ~ Whether the response data should be raw or not. You should only enable `raw_response` if you don't want all the additional processing or some other valid reason (e.g. some property not being present in parsed response).
- `text`: String ~ The text you want to get the information of.  

Result (**Object**):  
- `error`: Boolean ~ Whether there was any error or not.
- [Optional] `message`: String ~ If `error` is true, this will contain the error message.
- `result`: Object ~ The actual result of the request.

Description:
- This is a method for getting information of one word or multiple words (e.g. `Plot`, `Organic Plot`).

Examples:
```js
client.define({
  to: "en",
  text: "줄거리"
}).then(console.log).catch(console.error);
// -> { error: false, result: {...} }
client.define({
  from: "ko",
  to: "en",
  text: "Useless Nuisance"
}).then(console.log).catch(console.error);
// -> { error: false, result: {...} }
```
Responses Example:
```js
{
  "error": false,
  "result": {
    "is_word": true,
    "examples": [
      {
        "source": "NE Neungyule",
        "matchType": "allterm:proximity:1.000000",
        "translatedText": "그 영화의 <b>줄거리</b>는 얼토당토않았다",
        "text": "The storyline of the movie was too far-fetched."
      },
      {
        "source": "NE Neungyule",
        "matchType": "allterm:proximity:1.000000",
        "translatedText": "이 원고는 구조와 <b>줄거리</b>에 있어서 거의 흠이 없다.",
        "text": "This script is nearly flawless in structure and story."
      }
    ],
    "items": [
      {
        "entry": "줄거리",
        "subEntry": null,
        "matchType": "exact:entry",
        "hanjaEntry": null,
        "phoneticSigns": null,
        "pos": [
          {
            "type": null,
            "meanings": [
              {
                "meaning": "(broad/general/rough) summary, synopsis (pl. synopses), outline",
                "examples": [
                  {
                    "text": "<b>줄거리</b>를 간단히 소개해 주시겠습니까?",
                    "translatedText": "Could you give us a brief summary[plot synopsis; outline]?"
                  }
                ],
                "originalMeaning": "(broad/general/rough) summary, synopsis (pl. synopses), outline"
              }
            ]
          }
        ],
        "source": "ET-house Neungyule Korean-English Dictionary",
        "url": "https://en.dict.naver.com/#/entry/koen/e407ad0c3a6f4c52b1d582c992ae6699",
        "mUrl": "https://en.dict.naver.com/#/entry/koen/e407ad0c3a6f4c52b1d582c992ae6699",
        "expDicTypeForm": "단어",
        "locale": "en",
        "gdid": "f5c7c9836e7e07eff103900b8c4406f8"
      }
    ]
  }
}
```