# Example of how to update an existing project

The API allows updating partial metadata or replacing all metadata for the project.


## Load R package
```R
library(metadataeditr)
metadataeditr::set_api_key("paste-your-key")
metadataeditr::set_api_url("https://editor-website/index.php/api")
```

## Provide partial or all metadata for the project

 
```R

metadata=list(
  "idno"= "example-timeseries-project-idno-01",
  "series_description"= list(   
    "name"= "A new name for the indicator",
    "database_id"= "DEMO",
    "languages"= list(
      list(
        "name"= "French",
        "code"= "FR"
      )
    )
   )
)
```


## Make the API call

We are using the `partial_update` to `TRUE`, this will only update the fields specified in the `metadata` variable

```R
result<-metadataeditr::update_project(type="timeseries", 
                                      idno=project_metadata$idno, 
                                      project_metadata,partial_update = TRUE )
```

## Check status of the API request


```R
if (result$status_code!=200){
  stop(paste("Failed to update project",result$response$message))
}else{
  print("Project created successfully!")
  print(result$status_code)
  print(result$response)
}
```