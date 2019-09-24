library(rvest)  
library(stringr)  
page <- read_html("http://ghdx.healthdata.org/us-data")  

urls <- page %>% 

    html_nodes("a") %>%       # find all links

    html_attr("href") %>%     # get the url

    subset(grepl("\\.csv|\\.zip", .)) %>% # find those that end in xlsx

    .[[1]]  