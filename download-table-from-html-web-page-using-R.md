library(rvest)

webpage <- read_html("https://www.cdc.gov/reproductivehealth/maternalinfanthealth/smm/severe-morbidity-ICD.htm")

(
    tbls <- html_nodes(webpage, "table") %>%   
    .[1] %>%   
    html_table(fill = T) %>%   
    .[[1]])   
