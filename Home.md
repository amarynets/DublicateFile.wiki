Welcome to the DublicateFile wiki!
`Result Processor::process(InputList const& input)`
`{`
  `auto builder = Buidler{};`
  `for(auto& item: input)`
  `{`
    `builder.processItem(item);`
  `}`
  `return builder.takeResult();`
`}`

я делал так:
получаем список всех файлов и их размеры.
сортирую массив по размеру файлов и проверяем попарно, если размер сосведних файлов одинаковые, то считываю хэш первого мегабайта, если он совпал, то сравниваю файл побайтово.
