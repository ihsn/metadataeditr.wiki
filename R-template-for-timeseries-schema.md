An empty R template for Timeseries

```R
metadata = list(
  "idno"= "project-unique-user-defined-identifier",
  "metadata_information"= list(
    "title"= "string",
    "idno"= "string",
    "producers"= list(
      list(
        "name"= "string",
        "abbr"= "string",
        "affiliation"= "string",
        "role"= "string"
      )
    ),
    "prod_date"= "string",
    "version"= "string"
  ),
  "series_description"= list(
    "idno"= "string",
    "doi"= "string",
    "name"= "string",
    "database_id"= "string",
    "aliases"= list(
      list(
        "alias"= "string"
      )
    ),
    "alternate_identifiers"= list(
      list(
        "identifier"= "string",
        "name"= "string",
        "database"= "string",
        "uri"= "string",
        "notes"= "string"
      )
    ),
    "languages"= list(
      list(
        "name"= "string",
        "code"= "string"
      )
    ),
    "measurement_unit"= "string",
    "dimensions"= list(
      list(
        "name"= "string",
        "label"= "string",
        "description"= "string"
      )
    ),
    "release_calendar"= "string",
    "periodicity"= "string",
    "base_period"= "string",
    "definition_short"= "string",
    "definition_long"= "string",
    "definition_references"= list(
      list(
        "source"= "string",
        "uri"= "string",
        "note"= "string"
      )
    ),
    "statistical_concept"= "string",
    "concepts"= list(
      list(
        "name"= "string",
        "definition"= "string",
        "uri"= "string"
      )
    ),
    "data_collection"= list(
      "data_source"= "string",
      "method"= "string",
      "period"= "string",
      "note"= "string",
      "uri"= "string"
    ),
    "methodology"= "string",
    "derivation"= "string",
    "imputation"= "string",
    "adjustments"= list(
      "string"
    ),
    "missing"= "string",
    "validation_rules"= list(
      "string"
    ),
    "quality_checks"= "string",
    "quality_note"= "string",
    "sources_discrepancies"= "string",
    "series_break"= "string",
    "limitation"= "string",
    "themes"= list(
      list(
        "id"= "string",
        "name"= "string",
        "parent_id"= "string",
        "vocabulary"= "string",
        "uri"= "string"
      )
    ),
    "topics"= list(
      list(
        "id"= "string",
        "name"= "string",
        "parent_id"= "string",
        "vocabulary"= "string",
        "uri"= "string"
      )
    ),
    "disciplines"= list(
      list(
        "id"= "string",
        "name"= "string",
        "parent_id"= "string",
        "vocabulary"= "string",
        "uri"= "string"
      )
    ),
    "relevance"= "string",
    "mandate"= list(
      "mandate"= "string",
      "uri"= "string"
    ),
    "time_periods"= list(
      list(
        "start"= "string",
        "end"= "string",
        "notes"= "string"
      )
    ),
    "ref_country"= list(
      list(
        "name"= "string",
        "code"= "string"
      )
    ),
    "geographic_units"= list(
      list(
        "name"= "string",
        "code"= "string",
        "type"= "string"
      )
    ),
    "bbox"= list(
      list(
        "west"= "string",
        "east"= "string",
        "south"= "string",
        "north"= "string"
      )
    ),
    "aggregation_method"= "string",
    "disaggregation"= "string",
    "license"= list(
      list(
        "name"= "string",
        "uri"= "string",
        "note"= "string"
      )
    ),
    "confidentiality"= "string",
    "confidentiality_status"= "string",
    "confidentiality_note"= "string",
    "links"= list(
      list(
        "type"= "string",
        "description"= "string",
        "uri"= "string"
      )
    ),
    "api_documentation"= list(
      list(
        "description"= "string",
        "uri"= "string"
      )
    ),
    "authoring_entity"= list(
      list(
        "name"= "string",
        "affiliation"= "string",
        "abbreviation"= NULL,
        "email"= NULL,
        "uri"= "string"
      )
    ),
    "sources"= list(
      list(
        "id"= "string",
        "name"= "string",
        "organization"= "string",
        "type"= "string",
        "note"= "string"
      )
    ),
    "sources_note"= "string",
    "keywords"= list(
      list(
        "name"= "string",
        "vocabulary"= "string",
        "uri"= "string"
      )
    ),
    "acronyms"= list(
      list(
        "acronym"= "string",
        "expansion"= "string",
        "occurrence"= 0
      )
    ),
    "errata"= list(
      list(
        "date"= "string",
        "description"= "string"
      )
    ),
    "notes"= list(
      list(
        "note"= "string"
      )
    ),
    "related_indicators"= list(
      list(
        "code"= "string",
        "label"= "string",
        "uri"= "string",
        "relationship"= "string",
        "type"= "string"
      )
    ),
    "compliance"= list(
      list(
        "standard"= "string",
        "abbreviation"= "string",
        "custodian"= "string",
        "uri"= "string"
      )
    ),
    "framework"= list(
      list(
        "name"= "string",
        "abbreviation"= "string",
        "custodian"= "string",
        "description"= "string",
        "goal_id"= "string",
        "goal_name"= "string",
        "goal_description"= "string",
        "target_id"= "string",
        "target_name"= "string",
        "target_description"= "string",
        "indicator_id"= "string",
        "indicator_name"= "string",
        "indicator_description"= "string",
        "uri"= "string",
        "notes"= "string"
      )
    ),
    "series_groups"= list(
      list(
        "name"= "string",
        "description"= "string",
        "version"= "string",
        "uri"= "string"
      )
    ),
    "contacts"= list(
      list(
        "name"= "string",
        "role"= "string",
        "affiliation"= "string",
        "email"= "string",
        "telephone"= "string",
        "uri"= "string"
      )
    )
  ),
  "provenance"= list(
    list(
      "origin_description"= list(
        "harvest_date"= "string",
        "altered"= TRUE,
        "base_url"= "string",
        "identifier"= "string",
        "date_stamp"= "string",
        "metadata_namespace"= "string"
      )
    )
  ),
  "tags"= list(
    list(
      "tag"= "string",
      "tag_group"= "string"
    )
  ),
  "lda_topics"= list(
    list(
      "model_info"= list(
        list(
          "source"= "string",
          "author"= "string",
          "version"= "string",
          "model_id"= "string",
          "nb_topics"= 0,
          "description"= "string",
          "corpus"= "string",
          "uri"= "string"
        )
      ),
      "topic_description"= list(
        list(
          "topic_id"= NULL,
          "topic_score"= NULL,
          "topic_label"= "string",
          "topic_words"= list(
            list(
              "word"= "string",
              "word_weight"= 0
            )
          )
        )
      )
    )
  ),
  "embeddings"= list(
    list(
      "id"= "string",
      "description"= "string",
      "date"= "string",
      "vector"= NULL
    )
  ),
  "additional"= list()
)

```