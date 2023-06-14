
dados %>% group_by(munResNome) %>% count(sort = TRUE) %>% filter(munResNome == "São Paulo")