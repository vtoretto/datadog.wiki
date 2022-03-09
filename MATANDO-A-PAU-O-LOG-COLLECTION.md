Vamos encurtar a história aqui, firmão?!

A vida de um dogger ensina que, se é possível instalar o dd-agent, instale e poucas!

logs_enabled: true
logs_config:
  container_collect_all: false
  logs_dd_url: <ENDPOINT>:<PORT>
  logs_no_ssl: false
  processing_rules:
    - type: <RULE_TYPE>
      name: <RULE_NAME>
      pattern: <RULE_PATTERN>
  use_http: true
  use_tcp: true
  use_compression: true
  compression_level: 6
  batch_wait: 5
