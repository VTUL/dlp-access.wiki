```
{
  "siteId": {
    "S": "vtdlp"
  },
  "siteTitle": {
    "S": "VTDLP"
  },
  "siteName": {
    "S": "Virginia Tech Digital Library Platform"
  },
  "analyticsID": {
    "S": "example"
  },
  "assetBasePath": {
    "S": "https://img.cloud.lib.vt.edu/sites/html/default"
  },
  "sitePages": {
    "M": {
      "about": {
        "M": {
          "text": {
            "S": "About"
          },
          "local_url": {
            "S": "/about"
          },
          "data_url": {
            "S": "about.html"
          },
          "component": {
            "S": "AboutPage"
          }
        }
      }
    }
  },
  "homePage": {
    "M": {
      "staticImage": {
        "M": {
          "src": {
            "S": "https://img.cloud.lib.vt.edu/sites/images/default/cover_image.jpg"
          },
          "altText": {
            "S": ""
          },
          "showTitle": {
            "BOOL": true
          }
        }
      },
      "sponsors": {
        "L": [
          {
            "M": {
              "img": {
                "S": "https://img.cloud.lib.vt.edu/sites/images/default/sponsor1.png"
              },
              "alt": {
                "S": "CLIR"
              },
              "link": {
                "S": "https://www.clir.org/"
              }
            }
          },
          {
            "M": {
              "img": {
                "S": "https://img.cloud.lib.vt.edu/sites/images/default/sponsor2.png"
              },
              "alt": {
                "S": "IAWA"
              },
              "link": {
                "S": "https://spec.lib.vt.edu/iawa/"
              }
            }
          },
          {
            "M": {
              "img": {
                "S": "https://img.cloud.lib.vt.edu/sites/images/default/sponsor3.png"
              },
              "alt": {
                "S": "Virginia Tech Libraries"
              },
              "link": {
                "S": "https://lib.vt.edu/"
              }
            }
          },
          {
            "M": {
              "img": {
                "S": "https://img.cloud.lib.vt.edu/sites/images/default/sponsor4.png"
              },
              "alt": {
                "S": "Virginia Tech"
              },
              "link": {
                "S": "https://vt.edu/"
              }
            }
          }
        ]
      },
      "statement": {
        "S": "<div><h1>Virginia Tech Digital Library Platform</h1><p>Welcome to VTDLP. VTDLP is a cloud-native, digital libraries solution supporting preservation and access while taking advantage of the efficiencies of Amazon Web Services.</p></div>"
      },
      "mediaSection": {
        "M": {
          "title": {
            "S": "Welcome to the University Libraries at Virginia Tech"
          },
          "text": {
            "S": "The University Libraries play an essential role in furthering Virginia Tech\u2019s mission as a global land-grant university by providing a diversity of resources to produce, disseminate, use, share and sustain data and information."
          },
          "mediaEmbed": {
            "S": "<iframe src=\"https://www.youtube.com/embed/8fswmAtvCqI\" frameborder=\"0\" allow=\"accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture\" allowfullscreen></iframe>"
          },
          "link": {
            "S": "https://lib.vt.edu/"
          }
        }
      }
    }
  },
  "contact": {
    "L": [
      {
        "M": {
          "title": {
            "S": "Digital Library Development"
          },
          "email": {
            "S": "vtul-dev-g@vt.edu"
          },
          "group": {
            "S": ""
          },
          "department": {
            "S": "University Libraries (0434)"
          },
          "streetAddress": {
            "S": "560 Drillfield Drive"
          },
          "cityStateZip": {
            "S": "Blacksburg, VA 24061"
          },
          "phone": {
            "S": "(540)231-6170"
          }
        }
      }
    ]
  },
  "searchPage": {
    "M": {
      "facets": {
        "L": [
          {
            "M": {
              "label": {
                "S": "Category"
              },
              "name": {
                "S": "category"
              },
              "values": {
                "L": [
                  {
                    "S": "collection"
                  },
                  {
                    "S": "archive"
                  }
                ]
              }
            }
          },
          {
            "M": {
              "label": {
                "S": "Language"
              },
              "name": {
                "S": "language"
              },
              "values": {
                "L": [
                  {
                    "S": "en"
                  },
                  {
                    "S": "fr"
                  }
                ]
              }
            }
          },
          {
            "M": {
              "label": {
                "S": "Type"
              },
              "name": {
                "S": "resource_type"
              },
              "values": {
                "L": [
                  {
                    "S": "image"
                  },
                  {
                    "S": "Posters"
                  }
                ]
              }
            }
          }
        ]
      }
    }
  },
  "browseCollections": {
    "M": {
      "filter": {
        "M": {
          "field": {
            "S": "subject"
          },
          "values": {
            "L": [
              {
                "S": "All"
              }
            ]
          }
        }
      },
      "sort": {
        "L": [
          {
            "M": {
              "field": {
                "S": "title"
              },
              "direction": {
                "S": "asc"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "title"
              },
              "direction": {
                "S": "desc"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "start_date"
              },
              "direction": {
                "S": "desc"
              }
            }
          }
        ]
      }
    }
  },
  "displayedAttributes": {
    "M": {
      "collection": {
        "L": [
          {
            "M": {
              "field": {
                "S": "size"
              },
              "label": {
                "S": "Size"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "creator"
              },
              "label": {
                "S": "Creator"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "rights_statement"
              },
              "label": {
                "S": "Rights"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "date"
              },
              "label": {
                "S": "Date"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "subject"
              },
              "label": {
                "S": "Subject"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "language"
              },
              "label": {
                "S": "Language"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "identifier"
              },
              "label": {
                "S": "Identifier"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "bibliographic_citation"
              },
              "label": {
                "S": "Bibliographic citation"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "rights_holder"
              },
              "label": {
                "S": "Rights holder"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "related_url"
              },
              "label": {
                "S": "Related URL"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "provenance"
              },
              "label": {
                "S": "Provenance"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "belongs_to"
              },
              "label": {
                "S": "Belongs to"
              }
            }
          }
        ]
      },
      "archive": {
        "L": [
          {
            "M": {
              "field": {
                "S": "identifier"
              },
              "label": {
                "S": "Identifier"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "belongs_to"
              },
              "label": {
                "S": "Belongs to"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "bibliographic_citation"
              },
              "label": {
                "S": "Bibliographic citation"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "contributor"
              },
              "label": {
                "S": "Contributor"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "creator"
              },
              "label": {
                "S": "Creator"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "custom_key"
              },
              "label": {
                "S": "Permanent Link"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "format"
              },
              "label": {
                "S": "Format"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "language"
              },
              "label": {
                "S": "Language"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "location"
              },
              "label": {
                "S": "Location"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "medium"
              },
              "label": {
                "S": "Medium"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "resource_type"
              },
              "label": {
                "S": "Type"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "related_url"
              },
              "label": {
                "S": "Related URL"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "provenance"
              },
              "label": {
                "S": "Provenance"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "repository"
              },
              "label": {
                "S": "Repository"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "reference"
              },
              "label": {
                "S": "References"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "rights_holder"
              },
              "label": {
                "S": "Rights holder"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "rights_statement"
              },
              "label": {
                "S": "Rights"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "source"
              },
              "label": {
                "S": "Source"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "start_date"
              },
              "label": {
                "S": "Date"
              }
            }
          },
          {
            "M": {
              "field": {
                "S": "tags"
              },
              "label": {
                "S": "Tags"
              }
            }
          }
        ]
      }
    }
  }
}
```