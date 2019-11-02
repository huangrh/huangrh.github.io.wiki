> require(reshape2); require(data.table)  
> names(airquality) <- tolower(names(airquality))  
> aqm <- melt(airquality, id=c("month", "day"), na.rm=TRUE)  
> dcast(as.data.table(aqm), month + day ~ variable, value.var = c('value', 'value2'))  