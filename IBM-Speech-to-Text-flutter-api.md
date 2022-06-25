(1) Setting up iam authenticator:

`IamOptions options = await IamOptions(iamApiKey: <APIKEY>, url: <url>).build();`

(2) Invoke service:

`STTResult test = await SpeechToText(iamOptions: <options>, audioFile: <file>).run();`

(3) `STTResult.confidence`s contain a number of indicating how reliable the result is, and `STTResult.transcripts` are the transcripts phase by phase.

(4) Get full transcript result just invoke `STTResult.getAllTranscript()`.（若使用中文模型请勿调用，需进行UTF-8解码。）

(5) `%HESITATION` symbol might be included in the transcript, which means Watson detects a pause in speaking.

(6) Depending on the file type maybe you need to specify the audio encode type, just add a `contentType` @prama. Like: 

`SpeechToText(iamOptions: options, audioFile: aile,contentType: "audio/flac").run();`

Default `contentType`is `audio/wav`

List of encode types:

[`application/octet-stream`
, `audio/alaw`
, `audio/basic`
, `audio/flac`
, `audio/g729`
, `audio/l16`
, `audio/mp3`
, `audio/mpeg`
, `audio/mulaw`
, `audio/ogg`
, `audio/ogg;codecs=opus`
, `audio/ogg;codecs=vorbis`
, `audio/wav`
, `audio/webm`
, `audio/webm;codecs=opus`
, `audio/webm;codecs=vorbis`
]

(7) Also, you can specify a language model! If you like to converting Chinese speech to text, add `model` prama. For next-generation `Multimedia`and `Telephony`, you can enable `lowLatency` to `true`, to increase the recognition speed.

`SpeechToText(iamOptions: options, audioFile: aile,model: "zh-CN_Telephony",lowLatency: true).run();`

Default `model`is `en-US_BroadbandModel`

Models:

[`ar-AR_BroadbandModel`
, `ar-MS_BroadbandModel`
, `ar-MS_Telephony`
, `cs-CZ_Telephony`
, `de-DE_BroadbandModel`
, `de-DE_Multimedia`
, `de-DE_NarrowbandModel`
, `de-DE_Telephony`
, `en-AU_BroadbandModel`
, `en-AU_Multimedia`
, `en-AU_NarrowbandModel`
, `en-AU_Telephony`
, `en-GB_BroadbandModel`
, `en-GB_Multimedia`
, `en-GB_NarrowbandModel`
, `en-GB_Telephony`
, `en-IN_Telephony`
, `en-US_BroadbandModel`
, `en-US_Multimedia`
, `en-US_NarrowbandModel`
, `en-US_ShortForm_NarrowbandModel`
, `en-US_Telephony`
, `en-WW_Medical_Telephony`
, `es-AR_BroadbandModel`
, `es-AR_NarrowbandModel`
, `es-CL_BroadbandModel`
, `es-CL_NarrowbandModel`
, `es-CO_BroadbandModel`
, `es-CO_NarrowbandModel`
, `es-ES_BroadbandModel`
, `es-ES_NarrowbandModel`
, `es-ES_Multimedia`
, `es-ES_Telephony`
, `es-LA_Telephony`
, `es-MX_BroadbandModel`
, `es-MX_NarrowbandModel`
, `es-PE_BroadbandModel`
, `es-PE_NarrowbandModel`
, `fr-CA_BroadbandModel`
, `fr-CA_NarrowbandModel`
, `fr-CA_Telephony`
, `fr-FR_BroadbandModel`
, `fr-FR_Multimedia`
, `fr-FR_NarrowbandModel`
, `fr-FR_Telephony`
, `hi-IN_Telephony`
, `it-IT_BroadbandModel`
, `it-IT_NarrowbandModel`
, `it-IT_Multimedia`
, `it-IT_Telephony`
, `ja-JP_BroadbandModel`
, `ja-JP_Multimedia`
, `ja-JP_NarrowbandModel`
, `ko-KR_BroadbandModel`
, `ko-KR_Multimedia`
, `ko-KR_NarrowbandModel`
, `ko-KR_Telephony`
, `nl-BE_Telephony`
, `nl-NL_BroadbandModel`
, `nl-NL_NarrowbandModel`
, `nl-NL_Telephony`
, `pt-BR_BroadbandModel`
, `pt-BR_Multimedia`
, `pt-BR_NarrowbandModel`
, `pt-BR_Telephony`
, `zh-CN_BroadbandModel`
, `zh-CN_NarrowbandModel`
, `zh-CN_Telephony`
]

(8) As always, don't forget setting up the Flutter network errno control when using this piece of code :)

### Full Example

```dart
import 'package:ar_ai_messaging_uob/Watson/iam_option.dart';
import 'package:ar_ai_messaging_uob/Watson/speech_to_text.dart';

void main{
		String apikey = "V54HsAymPgGoYbINdYowOHxK7-ULgpTmAubGBFgg68E-";
		String url = "https://api.eu-gb.speech-to-text.watson.cloud.ibm.com/instances/30206445-a817-40a2-aac9-e5432636a66c";
		IamOptions options = await IamOptions(iamApiKey: apikey, url: url).build();
		STTResult test = await SpeechToText(iamOptions: options, audioFile: File("test/audio-file2.flac"),contentType: "audio/flac").run();
		print(test.getAllTranscript());
}
```