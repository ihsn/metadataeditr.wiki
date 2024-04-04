# Example for creating Timeseries project

## Load R package

```R
library(metadataeditr)
metadataeditr::set_api_key("paste-your-key")
metadataeditr::set_api_url("https://editor-website/index.php/api")
```


## Fill in metadata
```R

metadata=list(
  "type"= "timeseries",
  "idno"= "example-timeseries-project-idno-01",
  "series_description"= list(
    "idno"= "example-timeseries-01",
    "name"= "Example Timeseries - Travel services (% of commercial service exports)",
    "database_id"= "WDI",
    "languages"= list(
      list(
        "name"= "English",
        "code"= "EN"
      )
    ),
    "measurement_unit"= NULL,
    "dimensions"= list(
      list(
        "label"= "Year"
      ),
      list(
        "label"= "Geographic area",
        "description"= "Country/economy, country group, region"
      )
    ),
    "periodicity"= "Annual",
    "base_period"= NULL,
    "definition_short"= "",
    "definition_long"= "Travel services (% of commercial service exports) covers goods and services acquired from an economy by travelers in that economy for their own use during visits of less than one year for business or personal purposes. Travel services include the goods and services consumed by travelers, such as lodging and meals and transport (within the economy visited).",
    "methodology"= "The balance of payments (BoP) is a double-entry accounting system that shows all flows of goods and services into and out of an economy; all transfers that are the counterpart of real resources or financial claims provided to or by the rest of the world without a quid pro quo, such as donations and grants; and all changes in residents' claims on and liabilities to nonresidents that arise from economic transactions. All transactions are recorded twice - once as a credit and once as a debit. In principle the net balance should be zero, but in practice the accounts often do not balance, requiring inclusion of a balancing item, net errors and omissions.\n\nThe concepts and definitions underlying the data are based on the sixth edition of the International Monetary Fund's (IMF) Balance of Payments Manual (BPM6). Balance of payments data for 2005 onward will be presented in accord with the BPM6. The historical BPM5 data series will end with data for 2008, which can be accessed through the World Development Indicators archives.\n\nThe complete balance of payments methodology can be accessed through the International Monetary Fund website (www.imf.org/external/np/sta/bop/bop.htm).",
    "limitation"= "Balance of payments statistics, the main source of information on international trade in services, have many weaknesses. Disaggregation of important components may be limited and varies considerably across countries. There are inconsistencies in the methods used to report items. And the recording of major flows as net items is common (for example, insurance transactions are often recorded as premiums less claims). These factors contribute to a downward bias in the value of the service trade reported in the balance of payments.\n\nEfforts are being made to improve the coverage, quality, and consistency of these data. Eurostat and the Organisation for Economic Co-operation and Development, for example, are working together to improve the collection of statistics on trade in services in member countries.\n\nStill, difficulties in capturing all the dimensions of international trade in services mean that the record is likely to remain incomplete. Cross-border intrafirm service transactions, which are usually not captured in the balance of payments, have increased in recent years. An example is transnational corporations' use of mainframe computers around the clock for data processing, exploiting time zone differences between their home country and the host countries of their affiliates. Another important dimension of service trade not captured by conventional balance of payments statistics is establishment trade - sales in the host country by foreign affiliates. By contrast, cross-border intrafirm transactions in merchandise may be reported as exports or imports in the balance of payments.",
    "topics"= list(
      list(
        "name"= "Private Sector & Trade: Exports",
        "vocabulary"= "WDI topics"
      )
    ),
    "relevance"= "Trade in services differs from trade in goods because services are produced and consumed at the same time. Thus services to a traveler may be consumed in the producing country (for example, use of a hotel room) but are classified as imports of the traveler's country. In other cases services may be supplied from a remote location; for example, insurance services may be supplied from one location and consumed in another.",
    "time_periods"= list(
      list(
        "start"= "1960",
        "end"= "2022"
      )
    ),
    "ref_country"= list(
      list(
        "name"= "Aruba",
        "code"= "ABW"
      ),
      list(
        "name"= "Afghanistan",
        "code"= "AFG"
      ),
      list(
        "name"= "Angola",
        "code"= "AGO"
      ),
      list(
        "name"= "Albania",
        "code"= "ALB"
      )
      
    ),
    "geographic_units"= list(
      list(
        "name"= "Aruba",
        "code"= "ABW",
        "type"= "Country"
      ),
      list(
        "name"= "Africa Eastern and Southern",
        "code"= "AFE",
        "type"= "Region"
      )
    ),
    "aggregation_method"= "Weighted average",
    "license"= list(
      list(
        "name"= "CC BY-4.0",
        "uri"= "https://creativecommons.org/licenses/by/4.0/"
      )
    ),
    "links"= list(
      list(
        "type"= "WDI API",
        "description"= "Data in JSON",
        "uri"= "https://api.worldbank.org/v2/countries/all/indicators/tx.val.trvl.zs.wt?date=1960:2022&format=json"
      ),
      list(
        "type"= "WDI API",
        "description"= "Data in XML",
        "uri"= "https://api.worldbank.org/v2/countries/all/indicators/tx.val.trvl.zs.wt?date=1960:2022"
      ),
      list(
        "type"= "WDI API",
        "description"= "Metadata in JSON",
        "uri"= "https://api.worldbank.org/v2/sources/2/series/tx.val.trvl.zs.wt/metadata?format=json"
      ),
      list(
        "type"= "WDI API",
        "description"= "Metadata in XML",
        "uri"= "https://api.worldbank.org/v2/sources/2/series/tx.val.trvl.zs.wt/metadata"
      )
    ),
    "api_documentation"= list(
      list(
        "description"= "Developer Information webpage (detailed documentation of the WDI API)",
        "uri"= "https://datahelpdesk.worldbank.org/knowledgebase/topics/125589-developer-information"
      )
    ),
    "sources"= list(
      list(
        "name"= "International Monetary Fund, Balance of Payments Statistics Yearbook and data files."
      )
    ),
    "notes"= NULL
  )
)
```

## Call `create_project` to create a new project

```R
result<-metadataeditr::create_project(type="timeseries", idno=metadata$idno, metadata)
```

## Check status of the API request

```R
if (result$status_code!=200){
  stop(paste("Failed to create project",result$response$message))
}else{
  print("Project created successfully!")
  print(result$status_code)
  print(result$response)
}
```
