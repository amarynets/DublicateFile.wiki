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