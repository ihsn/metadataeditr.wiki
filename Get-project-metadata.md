# Example - Get project Metadata as JSON

## Load R package

```R
library(metadataeditr)
metadataeditr::set_api_key("paste-your-key")
metadataeditr::set_api_url("https://editor-website/index.php/api")
```

## Option 1 - using project auto-generated numeric ID

```R
result<-metadataeditr::project_by_id(300)
```

## Option 2 - using project user-defined IDNO

```R
result<-metadataeditr::project_by_idno(idno="your-project-idno")
```


## Check status of the API request

```R
if (result$status_code!=200){
  stop(paste("Failed to load project",result$response$message))
}
```

## Preview metadata using Rstudio View

```R
View(result$response$project$metadata)
```
