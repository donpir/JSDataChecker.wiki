The library supports messages in the following languages: English, Italian, France, and Dutch. In this way, the warning messages, errors on the datasets, and descriptions of the column types are translated. By default the language is the English. 

In order to change the language, you need to provide a third parameter, the options specifying the language "EN", "FR", "IT" or "NL".

`infos = _converter.inferJsonDataType(jsonDataset, path, { language: "NL" });`

The system is extensible and other languages can be easily added.