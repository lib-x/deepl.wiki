## Translate
Path `https://api.deepl.com/jsonrpc?method=LMT_handle_jobs`

Method `Post`

Payload 
```json
{"jsonrpc":"2.0","method": "LMT_handle_jobs","params":{"jobs":[{"kind":"default","sentences":[{"text":"<P>我是妈妈的掌上明珠</P>","id":1,"prefix":""}],"raw_en_context_before":[],"raw_en_context_after":[],"preferred_num_beams":4}],"lang":{"target_lang":"EN","preference":{"weight":{},"default":"default"},"source_lang_computed":"ZH"},"priority":1,"commonJobParams":{"quality":"normal","regionalVariant":"en-US","mode":"translate","browserType":1,"textType":"richtext"},"timestamp":1728974546365},"id":21620022}
```
Response
```json
{
    "jsonrpc": "2.0",
    "id": 21620022,
    "result": {
        "translations": [
            {
                "beams": [
                    {
                        "sentences": [
                            {
                                "text": "<P>I'm the apple of my mother's eye.</P>",
                                "ids": [
                                    1
                                ]
                            }
                        ],
                        "num_symbols": 13
                    },
                    {
                        "sentences": [
                            {
                                "text": "<P>I'm the apple of my mom's eye.</P>",
                                "ids": [
                                    1
                                ]
                            }
                        ],
                        "num_symbols": 13
                    },
                    {
                        "sentences": [
                            {
                                "text": "<P>I'm the apple of my mother's eye</P>",
                                "ids": [
                                    1
                                ]
                            }
                        ],
                        "num_symbols": 12
                    },
                    {
                        "sentences": [
                            {
                                "text": "<P>I'm the apple of my mama's eye.</P>",
                                "ids": [
                                    1
                                ]
                            }
                        ],
                        "num_symbols": 14
                    }
                ],
                "quality": "normal"
            }
        ],
        "target_lang": "EN",
        "source_lang": "ZH",
        "source_lang_is_confident": false,
        "detectedLanguages": {}
    }
}
```