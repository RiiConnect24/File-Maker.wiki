## Forecast.bin

### Header
| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u32 | Version | This seems to always be 0. |
| u32 | File Size |  |
| u32 | CRC32 |  |
| u32 | Opening Timestamp | Timestamp is minutes since 2000. |
| u32 | Closing Timestamp | Timestamp is minutes since 2000. |
| u32 (little endian) | Country Code | See Country Codes for a list of country codes. |
| u8 | Language Code | See Language Codes for a list of language codes. |
| u8 | Unknown |  |
| u8 | Unknown |  |
| u8 | Padding |  |
| u32 | Message Offset | If this is set, it will display a message at start. |
| u32 | Long Forecast Entry Number | See #Long Forecast Table for the file structure. |
| u32 | Long Forecast Table Offset |  |
| u32 | Short Forecast Entry Number | See #Short Forecast Table for the file structure. |
| u32 | Short Forecast Table Offset |  |
| u32 | Weather Condition Codes Entry Number | See #Weather Condition Codes Table for the file structure. |
| u32 | Weather Condition Codes Table Offset |  |
| u32 | UV Index Entry Number | See #UV Index Table for the file structure. |
| u32 | UV Index Table Offset |  |
| u32 | Laundry Index Entry Number | See #Laundry Index Table for the file structure. |
| u32 | Laundry Index Table Offset |  |
| u32 | Pollen Count Entry Number | See #Pollen Count Table for the file structure. |
| u32 | Pollen Count Table Offset |  |
| u32 | Location Entry Number | See #Location Table for the file structure. |
| u32 | Location Table Offset |  |

### Long Forecast Table
| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u8 | Country Code | See Country Codes for a list of country codes. |
| u8 | Region Code |  |
| u8 | Location Code |  |
| u32 | Local Timestamp | Timestamp is minutes since 2000. |
| u32 | Global Timestamp | Timestamp is minutes since 2000. |
| u32 | Unknown |  |
| u16 | Today Forecast |  |
| u16 | Today 6 Hour Forecast (12 am to 6 am) |  |
| u16 | Today 6 Hour Forecast (6 am to 12 pm) |  |
| u16 | Today 6 Hour Forecast (12 pm to 6 pm) |  |
| u16 | Today 6 Hour Forecast (6 pm to 12 am) |  |
| s8 | Today High Temperature in Celsius |  |
| s8 | Today High Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Today Low Temperature in Celsius |  |
| s8 | Today Low Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Today High Temperature in Fahrenheit |  |
| s8 | Today High Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| s8 | Today Low Temperature in Fahrenheit |  |
| s8 | Today Low Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (12 am to 6 am) | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (6 am to 12 pm) | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (12 pm to 6 pm) | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (6 pm to 12 am) | Only used for the Japanese version of this Channel. |
| u8 | Today Wind Direction | See #Wind Directions for the values. |
| u8 | Today Wind Speed in Kilometers per Hour |  |
| u8 | Today Wind Speed in Miles Per Hour |  |
| u16 | Tomorrow Forecast |  |
| u16 | Tomorrow 6 Hour Forecast (12 am to 6 am) |  |
| u16 | Tomorrow 6 Hour Forecast (6 am to 12 pm) |  |
| u16 | Tomorrow 6 Hour Forecast (12 pm to 6 pm) |  |
| u16 | Tomorrow 6 Hour Forecast (6 pm to 12 am) |  |
| s8 | Tomorrow High Temperature in Celsius |  |
| s8 | Tomorrow High Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Tomorrow Low Temperature in Celsius |  |
| s8 | Tomorrow Low Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Tomorrow High Temperature in Fahrenheit |  |
| s8 | Tomorrow High Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| s8 | Tomorrow Low Temperature in Fahrenheit |  |
| s8 | Tomorrow Low Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (12 am to 6 am) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (6 am to 12 pm) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (12 pm to 6 pm) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (6 pm to 12 am) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow Wind Direction | See #Wind Directions for the values. |
| u8 | Tomorrow Wind Speed in Kilometers per Hour |  |
| u8 | UV Index |  |
| u8 | Laundry Index | Only used for the Japanese version of this Channel. |
| u8 | Pollen Count | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 1 |  |
| u8 | Five Day Forecast Day 1 Temperature in Celsius High |  |
| u8 | Five Day Forecast Day 1 Temperature in Celsius Low |  |
| u8 | Five Day Forecast Day 1 Temperature in Fahrenheit High |  |
| u8 | Five Day Forecast Day 1 Temperature in Fahrenheit Low |  |
| u8 | Five Day Forecast Day 1 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 2 |  |
| u8 | Five Day Forecast Day 2 Temperature in Celsius High |  |
| u8 | Five Day Forecast Day 2 Temperature in Celsius Low |  |
| u8 | Five Day Forecast Day 2 Temperature in Fahrenheit High |  |
| u8 | Five Day Forecast Day 2 Temperature in Fahrenheit Low |  |
| u8 | Five Day Forecast Day 2 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 3 |  |
| u8 | Five Day Forecast Day 3 Temperature in Celsius High |  |
| u8 | Five Day Forecast Day 3 Temperature in Celsius Low |  |
| u8 | Five Day Forecast Day 3 Temperature in Fahrenheit High |  |
| u8 | Five Day Forecast Day 3 Temperature in Fahrenheit Low |  |
| u8 | Five Day Forecast Day 3 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 4 |  |
| u8 | Five Day Forecast Day 4 Temperature in Celsius High |  |
| u8 | Five Day Forecast Day 4 Temperature in Celsius Low |  |
| u8 | Five Day Forecast Day 4 Temperature in Fahrenheit High |  |
| u8 | Five Day Forecast Day 4 Temperature in Fahrenheit Low |  |
| u8 | Five Day Forecast Day 4 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 5 |  |
| u8 | Five Day Forecast Day 5 Temperature in Celsius High |  |
| u8 | Five Day Forecast Day 5 Temperature in Celsius Low |  |
| u8 | Five Day Forecast Day 5 Temperature in Fahrenheit High |  |
| u8 | Five Day Forecast Day 5 Temperature in Fahrenheit Low |  |
| u8 | Five Day Forecast Day 5 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 6 | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 6 Temperature in Celsius High | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 6 Temperature in Celsius Low | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 6 Temperature in Fahrenheit High | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 6 Temperature in Fahrenheit Low | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 6 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |
| u16 | Five Day Forecast Day 7 | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 7 Temperature in Celsius High | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 7 Temperature in Celsius Low | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 7 Temperature in Fahrenheit High | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 7 Temperature in Fahrenheit Low | Only used for the Japanese version of this Channel. |
| u8 | Five Day Forecast Day 7 Precipitation | Only used for the Japanese version of this Channel. |
| u8 | Padding |  |

### Wind Directions
| Number | Value |
:-----:|:-----:
| 0      | None  |
| 1      | NNE   |
| 2      | NE    |
| 3      | ENE   |
| 4      | E     |
| 5      | ESE   |
| 6      | SE    |
| 7      | SSE   |
| 8      | S     |
| 9      | SSW   |
| 10     | SW    |
| 11     | WSW   |
| 12     | W     |
| 13     | WNW   |
| 14     | NW    |
| 15     | NNW   |
| 16     | N     |

### Short Forecast Table
| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u8 | Country Code | See Country Codes for a list of country codes. |
| u8 | Region Code |  |
| u8 | Location Code |  |
| u32 | Local Timestamp | Timestamp is minutes since 2000. |
| u32 | Global Timestamp | Timestamp is minutes since 2000. |
| u32 | Padding |  |
| u16 | Today Forecast |  |
| u16 | Today 6 Hour Forecast (12 am to 6 am) |  |
| u16 | Today 6 Hour Forecast (6 am to 12 pm) |  |
| u16 | Today 6 Hour Forecast (12 pm to 6 pm) |  |
| u16 | Today 6 Hour Forecast (6 pm to 12 am) |  |
| s8 | Today High Temperature in Celsius |  |
| s8 | Today High Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Today Low Temperature in Celsius |  |
| s8 | Today Low Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Today High Temperature in Fahrenheit |  |
| s8 | Today High Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| s8 | Today Low Temperature in Fahrenheit |  |
| s8 | Today Low Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (12 am to 6 am) | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (6 am to 12 pm) | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (12 pm to 6 pm) | Only used for the Japanese version of this Channel. |
| u8 | Today 6 Hour Precipitation (6 pm to 12 am) | Only used for the Japanese version of this Channel. |
| u8 | Today Wind Direction | See #Wind Directions for the values. |
| u8 | Today Wind Speed in Kilometers per Hour |  |
| u8 | Today Wind Speed in Miles Per Hour |  |
| u8 | Unknown |  |
| u8 | Unknown |  |
| u8 | Unknown |  |
| u16 | Tomorrow Forecast |  |
| u16 | Tomorrow 6 Hour Forecast (12 am to 6 am) |  |
| u16 | Tomorrow 6 Hour Forecast (6 am to 12 pm) |  |
| u16 | Tomorrow 6 Hour Forecast (12 pm to 6 pm) |  |
| u16 | Tomorrow 6 Hour Forecast (6 pm to 12 am) |  |
| s8 | Tomorrow High Temperature in Celsius |  |
| s8 | Tomorrow High Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Tomorrow Low Temperature in Celsius |  |
| s8 | Tomorrow Low Temperature in Celsius Difference | Only used for the Japanese version of this Channel. |
| s8 | Tomorrow High Temperature in Fahrenheit |  |
| s8 | Tomorrow High Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| s8 | Tomorrow Low Temperature in Fahrenheit |  |
| s8 | Tomorrow Low Temperature in Fahrenheit Difference | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (12 am to 6 am) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (6 am to 12 pm) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (12 pm to 6 pm) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow 6 Hour Precipitation (6 pm to 12 am) | Only used for the Japanese version of this Channel. |
| u8 | Tomorrow Wind Direction | See #Wind Directions for the values. |
| u8 | Tomorrow Wind Speed in Kilometers per Hour |  |
| u8 | UV Index |  |
| u8 | Laundry Index | Only used for the Japanese version of this Channel. |
| u8 | Pollen Count | Only used for the Japanese version of this Channel. |

### Weather Condition Codes Table

| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u16 | Weather Icon Code 1 |  |  |
| u16 | Weather Icon Code 2 | See #Weather Icons for the icons. |  |
| u32 | Weather Text Offset |  |  |

#### Japan

| Code | Icon | Code | Icon |
:-----:|:-----:|:-----:|:-----:
| 0001 | ![](https://rc24.xyz/images/forecast_images/0001.png) | 8001 | ![](https://rc24.xyz/images/forecast_images/8001.png) |
| 0002 | ![](https://rc24.xyz/images/forecast_images/0002.png) | 8002 | ![](https://rc24.xyz/images/forecast_images/8002.png) |
| 0003 | ![](https://rc24.xyz/images/forecast_images/0003.png) | 8003 | ![](https://rc24.xyz/images/forecast_images/8003.png) |
| 0004 | ![](https://rc24.xyz/images/forecast_images/0004.png) | 8004 | ![](https://rc24.xyz/images/forecast_images/8004.png) |
| 0005 | ![](https://rc24.xyz/images/forecast_images/0005.png) | 8005 | ![](https://rc24.xyz/images/forecast_images/8005.png) |
| 0006 | ![](https://rc24.xyz/images/forecast_images/0006.png) | 8006 | ![](https://rc24.xyz/images/forecast_images/8006.png) |
| 0007 | ![](https://rc24.xyz/images/forecast_images/0007.png) | 8007 | ![](https://rc24.xyz/images/forecast_images/8007.png) |
| 0008 | ![](https://rc24.xyz/images/forecast_images/0008.png) | 8008 | ![](https://rc24.xyz/images/forecast_images/8008.png) |
| 0009 | ![](https://rc24.xyz/images/forecast_images/0009.png) | 8009 | ![](https://rc24.xyz/images/forecast_images/8009.png) |
| 000A | ![](https://rc24.xyz/images/forecast_images/000A.png) | 800A | ![](https://rc24.xyz/images/forecast_images/000A.png) |
| 000B | ![](https://rc24.xyz/images/forecast_images/000B.png) | 800B | ![](https://rc24.xyz/images/forecast_images/800B.png) |
| 000C | ![](https://rc24.xyz/images/forecast_images/000C.png) | 800C | ![](https://rc24.xyz/images/forecast_images/000C.png) |
| 000D | ![](https://rc24.xyz/images/forecast_images/000D.png) | 800D | ![](https://rc24.xyz/images/forecast_images/000D.png) |
| 000E | ![](https://rc24.xyz/images/forecast_images/000E.png) | 800E | ![](https://rc24.xyz/images/forecast_images/000E.png) |
| 000F | ![](https://rc24.xyz/images/forecast_images/000F.png) | 800F | ![](https://rc24.xyz/images/forecast_images/800F.png) |
| 0010 | ![](https://rc24.xyz/images/forecast_images/0010.png) | 8010 | ![](https://rc24.xyz/images/forecast_images/0010.png) |
| 0011 | ![](https://rc24.xyz/images/forecast_images/0011.png) | 8011 | ![](https://rc24.xyz/images/forecast_images/0011.png) |
| 0012 | ![](https://rc24.xyz/images/forecast_images/0012.png) | 8012 | ![](https://rc24.xyz/images/forecast_images/0012.png) |
| 0013 | ![](https://rc24.xyz/images/forecast_images/0013.png) | 80133 | ![](https://rc24.xyz/images/forecast_images/0013.png) |
| 0014 | ![](https://rc24.xyz/images/forecast_images/0014.png) | 8014 | ![](https://rc24.xyz/images/forecast_images/8014.png) |
| 0015 | ![](https://rc24.xyz/images/forecast_images/0015.png) | 8015 | ![](https://rc24.xyz/images/forecast_images/0015.png) |
| 0016 | ![](https://rc24.xyz/images/forecast_images/0016.png) | 8016 | ![](https://rc24.xyz/images/forecast_images/0016.png) |
| 0017 | ![](https://rc24.xyz/images/forecast_images/0017.png) | 8017 | ![](https://rc24.xyz/images/forecast_images/8017.png) |
| 0018 | ![](https://rc24.xyz/images/forecast_images/0018.png) | 8018 | ![](https://rc24.xyz/images/forecast_images/0018.png) |
| 0019 | ![](https://rc24.xyz/images/forecast_images/0019.png) | 8019 | ![](https://rc24.xyz/images/forecast_images/0019.png) |
| 001A | ![](https://rc24.xyz/images/forecast_images/001A.png) | 801A | ![](https://rc24.xyz/images/forecast_images/001A.png) |
| 001B | ![](https://rc24.xyz/images/forecast_images/001B.png) | 801B | ![](https://rc24.xyz/images/forecast_images/801B.png) |
| 001C | ![](https://rc24.xyz/images/forecast_images/001C.png) | 801C | ![](https://rc24.xyz/images/forecast_images/001C.png) |
| 001D | ![](https://rc24.xyz/images/forecast_images/001D.png) | 801D | ![](https://rc24.xyz/images/forecast_images/801D.png) |
| 001E | ![](https://rc24.xyz/images/forecast_images/001E.png) | 801E | ![](https://rc24.xyz/images/forecast_images/001E.png) |
| 001F | ![](https://rc24.xyz/images/forecast_images/001F.png) | 801F | ![](https://rc24.xyz/images/forecast_images/001F.png) |
| 0020 | ![](https://rc24.xyz/images/forecast_images/0020.png) | 8020 | ![](https://rc24.xyz/images/forecast_images/0020.png) |
| 0021 | ![](https://rc24.xyz/images/forecast_images/0021.png) | 8021 | ![](https://rc24.xyz/images/forecast_images/0021.png) |

#### International

| Code | Icon | Code | Icon |
:-----:|:-----:|:-----:|:-----:
| 0065 | ![](https://rc24.xyz/images/forecast_images/0065.png) | 8065 | ![](https://rc24.xyz/images/forecast_images/8065.png) |
| 0066 | ![](https://rc24.xyz/images/forecast_images/0066.png) | 8066 | ![](https://rc24.xyz/images/forecast_images/8066.png) |
| 0067 | ![](https://rc24.xyz/images/forecast_images/0067.png) | 8067 | ![](https://rc24.xyz/images/forecast_images/8067.png) |
| 0068 | ![](https://rc24.xyz/images/forecast_images/0068.png) | 8068 | ![](https://rc24.xyz/images/forecast_images/8068.png) |
| 0069 | ![](https://rc24.xyz/images/forecast_images/0069.png) | 8069 | ![](https://rc24.xyz/images/forecast_images/8069.png) |
| 006A | ![](https://rc24.xyz/images/forecast_images/006A.png) | 806A | ![](https://rc24.xyz/images/forecast_images/006A.png) |
| 006B | ![](https://rc24.xyz/images/forecast_images/006B.png) | 806B | ![](https://rc24.xyz/images/forecast_images/806B.png) |
| 006C | ![](https://rc24.xyz/images/forecast_images/006C.png) | 806C | ![](https://rc24.xyz/images/forecast_images/006C.png) |
| 006D | ![](https://rc24.xyz/images/forecast_images/006D.png) | 806D | ![](https://rc24.xyz/images/forecast_images/006D.png) |
| 006E | ![](https://rc24.xyz/images/forecast_images/006E.png) | 806E | ![](https://rc24.xyz/images/forecast_images/006E.png) |
| 006F | ![](https://rc24.xyz/images/forecast_images/006F.png) | 806F | ![](https://rc24.xyz/images/forecast_images/006F.png) |
| 0070 | ![](https://rc24.xyz/images/forecast_images/0070.png) | 8070 | ![](https://rc24.xyz/images/forecast_images/8070.png) |
| 0071 | ![](https://rc24.xyz/images/forecast_images/0071.png) | 8071 | ![](https://rc24.xyz/images/forecast_images/0071.png) |
| 0072 | ![](https://rc24.xyz/images/forecast_images/0072.png) | 8072 | ![](https://rc24.xyz/images/forecast_images/0072.png) |
| 0073 | ![](https://rc24.xyz/images/forecast_images/0073.png) | 8073 | ![](https://rc24.xyz/images/forecast_images/0073.png) |
| 0074 | ![](https://rc24.xyz/images/forecast_images/0074.png) | 8074 | ![](https://rc24.xyz/images/forecast_images/0074.png) |
| 0075 | ![](https://rc24.xyz/images/forecast_images/0075.png) | 8075 | ![](https://rc24.xyz/images/forecast_images/8075.png) |
| 0076 | ![](https://rc24.xyz/images/forecast_images/0076.png) | 8076 | ![](https://rc24.xyz/images/forecast_images/0076.png) |
| 0077 | ![](https://rc24.xyz/images/forecast_images/0077.png) | 8077 | ![](https://rc24.xyz/images/forecast_images/0077.png) |
| 0078 | ![](https://rc24.xyz/images/forecast_images/0078.png) | 8078 | ![](https://rc24.xyz/images/forecast_images/0078.png) |
| 0079 | ![](https://rc24.xyz/images/forecast_images/0079.png) | 8079 | ![](https://rc24.xyz/images/forecast_images/0079.png) |
| 007A | ![](https://rc24.xyz/images/forecast_images/007A.png) | 807A | ![](https://rc24.xyz/images/forecast_images/007A.png) |
| 007B | ![](https://rc24.xyz/images/forecast_images/007B.png) | 807B | ![](https://rc24.xyz/images/forecast_images/007B.png) |
| 007C | ![](https://rc24.xyz/images/forecast_images/007C.png) | 807C | ![](https://rc24.xyz/images/forecast_images/007C.png) |
| 007D | ![](https://rc24.xyz/images/forecast_images/007D.png) | 807D | ![](https://rc24.xyz/images/forecast_images/007D.png) |
| 007E | ![](https://rc24.xyz/images/forecast_images/007E.png) | 807E | ![](https://rc24.xyz/images/forecast_images/007E.png) |

### UV Index Table

| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u32 (little endian) | UV Index Code |  |
| u32 | UV Index Text Offset |  |

### Laundry Index Table

| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u32 (little endian) | Laundry Index Code |  |
| u32 | Laundry Index Text Offset |  |

### Pollen Count Table

| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u32 (little endian) | Pollen Count Code |  |
| u32 | Pollen Count Text Offset |  |

### Location Table

| Data Type | Name | Notes |
:-----:|:-----:|:-----:
| u8 | Country Code |  |  |  |
| u8 | Region Code |  |  |  |
| u16 | Location Code |  |  |  |
| u32 | City Text Offset |  |  |  |
| u32 | Region Text Offset |  |  |  |
| u32 | Country Text Offset |  |  |  |
| u16 | Latitude Coordinates | Coordinates work by taking normal longitude or latitude and then taking the degrees of a full circle (360) and dividing it by 65536 (Maximum value an unsigned 16 bit integer can store). This will give you about 0.0055. Now take 65536 (Maximum value an unsigned 16 bit integer can store) subtract the longitude or latitude divided by 0.0055 and then you have the coordinates the Globe uses. |
| u16 | Longitude Coordinates | Coordinates work by taking normal longitude or latitude and then taking the degrees of a full circle (360) and dividing it by 65536 (Maximum value an unsigned 16 bit integer can store). This will give you about 0.0055. Now take 65536 (Maximum value an unsigned 16 bit integer can store) subtract the longitude or latitude divided by 0.0055 and then you have the coordinates the Globe uses. |
| u8 | Location Zoom 1 |  |  |  |
| u8 | Location Zoom 2 |  |  |  |
| u16 | Unknown |  |  |  |