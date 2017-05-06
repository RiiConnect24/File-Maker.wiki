<h2><span class="mw-headline" id="File_Structure">File Structure</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=2" title="Edit section: File Structure">edit</a><span class="mw-editsection-bracket">]</span></span></h2>
<h3><span class="mw-headline" id="Header">Header</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=3" title="Edit section: Header">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u32
</th>
<th> Version
</th>
<th> This seems to always be 0.
</th></tr>
<tr>
<th> u32
</th>
<th> File Size
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> CRC32
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Opening Timestamp
</th>
<th> Timestamp is minutes since 2000.
</th></tr>
<tr>
<th> u32
</th>
<th> Closing Timestamp
</th>
<th> Timestamp is minutes since 2000.
</th></tr>
<tr>
<th> u32 (little endian)
</th>
<th> Country Code
</th>
<th> See Country Codes for a list of country codes.
</th></tr>
<tr>
<th> u8
</th>
<th> Language Code
</th>
<th> See Language Codes for a list of language codes.
</th></tr>
<tr>
<th> u8
</th>
<th> Unknown
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Unknown
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Message Offset
</th>
<th> If this is set, it will display a message at start.
</th></tr>
<tr>
<th> u32
</th>
<th> Long Forecast Entry Number
</th>
<th> See <a href="#Long_Forecast_Table">#Long Forecast Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> Long Forecast Table Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Short Forecast Entry Number
</th>
<th> See <a href="#Short_Forecast_Table">#Short Forecast Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> Short Forecast Table Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Weather Condition Codes Entry Number
</th>
<th> See <a href="#Weather_Condition_Codes_Table">#Weather Condition Codes Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> Weather Condition Codes Table Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> UV Index Entry Number
</th>
<th> See <a href="#UV_Index_Table">#UV Index Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> UV Index Table Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Laundry Index Entry Number
</th>
<th> See <a href="#Laundry_Index_Table">#Laundry Index Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> Laundry Index Table Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Pollen Count Entry Number
</th>
<th> See <a href="#Pollen_Count_Table">#Pollen Count Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> Pollen Count Table Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Location Entry Number
</th>
<th> See <a href="#Location_Table">#Location Table</a> for the file structure.
</th></tr>
<tr>
<th> u32
</th>
<th> Location Table Offset
</th>
<th>
</th></tr></table>
<h3><span class="mw-headline" id="Long_Forecast_Table">Long Forecast Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=4" title="Edit section: Long Forecast Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u8
</th>
<th> Country Code
</th>
<th> See <a href="/index.php/Country_Codes" title="Country Codes">Country Codes</a> for a list of country codes.
</th></tr>
<tr>
<th> u8
</th>
<th> Region Code
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Location Code
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Local Timestamp
</th>
<th> Timestamp is minutes since 2000.
</th></tr>
<tr>
<th> u32
</th>
<th> Global Timestamp
</th>
<th> Timestamp is minutes since 2000.
</th></tr>
<tr>
<th> u32
</th>
<th> Unknown
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today Forecast
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (12 am to 6 am)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (6 am to 12 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (12 pm to 6 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (6 pm to 12 am)
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (12 am to 6 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (6 am to 12 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (12 pm to 6 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (6 pm to 12 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today Wind Direction
</th>
<th> See <a href="#Wind_Directions">#Wind Directions</a> for the values.
</th></tr>
<tr>
<th> u8
</th>
<th> Today Wind Speed in Kilometers per Hour
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Today Wind Speed in Miles Per Hour
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow Forecast
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (12 am to 6 am)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (6 am to 12 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (12 pm to 6 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (6 pm to 12 am)
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (12 am to 6 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (6 am to 12 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (12 pm to 6 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (6 pm to 12 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow Wind Direction
</th>
<th> See <a href="#Wind_Directions">#Wind Directions</a> for the values.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow Wind Speed in Kilometers per Hour
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> UV Index
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Laundry Index
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Pollen Count
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 1
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 1 Temperature in Celsius High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 1 Temperature in Celsius Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 1 Temperature in Fahrenheit High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 1 Temperature in Fahrenheit Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 1 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 2
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 2 Temperature in Celsius High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 2 Temperature in Celsius Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 2 Temperature in Fahrenheit High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 2 Temperature in Fahrenheit Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 2 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 3
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 3 Temperature in Celsius High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 3 Temperature in Celsius Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 3 Temperature in Fahrenheit High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 3 Temperature in Fahrenheit Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 3 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 4
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 4 Temperature in Celsius High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 4 Temperature in Celsius Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 4 Temperature in Fahrenheit High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 4 Temperature in Fahrenheit Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 4 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 5
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 5 Temperature in Celsius High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 5 Temperature in Celsius Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 5 Temperature in Fahrenheit High
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 5 Temperature in Fahrenheit Low
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 5 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 6
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 6 Temperature in Celsius High
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 6 Temperature in Celsius Low
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 6 Temperature in Fahrenheit High
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 6 Temperature in Fahrenheit Low
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 6 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Five Day Forecast Day 7
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 7 Temperature in Celsius High
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 7 Temperature in Celsius Low
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 7 Temperature in Fahrenheit High
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 7 Temperature in Fahrenheit Low
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Five Day Forecast Day 7 Precipitation
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Padding
</th>
<th>
</th></tr></table>
<h3><span class="mw-headline" id="Wind_Directions">Wind Directions</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=5" title="Edit section: Wind Directions">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">
<tr>
<th scope="col"> Number
</th>
<th scope="col"> Value
</th></tr>
<tr>
<th> 0
</th>
<th> None
</th></tr>
<tr>
<th> 1
</th>
<th> NNE
</th></tr>
<tr>
<th> 2
</th>
<th> NE
</th></tr>
<tr>
<th> 3
</th>
<th> ENE
</th></tr>
<tr>
<th> 4
</th>
<th> E
</th></tr>
<tr>
<th> 5
</th>
<th> ESE
</th></tr>
<tr>
<th> 6
</th>
<th> SE
</th></tr>
<tr>
<th> 7
</th>
<th> SSE
</th></tr>
<tr>
<th> 8
</th>
<th> S
</th></tr>
<tr>
<th> 9
</th>
<th> SSW
</th></tr>
<tr>
<th> 10
</th>
<th> SW
</th></tr>
<tr>
<th> 11
</th>
<th> WSW
</th></tr>
<tr>
<th> 12
</th>
<th> W
</th></tr>
<tr>
<th> 13
</th>
<th> WNW
</th></tr>
<tr>
<th> 14
</th>
<th> NW
</th></tr>
<tr>
<th> 15
</th>
<th> NNW
</th></tr>
<tr>
<th> 16
</th>
<th> N
</th></tr></table>
<h3><span class="mw-headline" id="Short_Forecast_Table">Short Forecast Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=6" title="Edit section: Short Forecast Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u8
</th>
<th> Country Code
</th>
<th> See <a href="/index.php/Country_Codes" title="Country Codes">Country Codes</a> for a list of country codes.
</th></tr>
<tr>
<th> u8
</th>
<th> Region Code
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Location Code
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Local Timestamp
</th>
<th> Timestamp is minutes since 2000.
</th></tr>
<tr>
<th> u32
</th>
<th> Global Timestamp
</th>
<th> Timestamp is minutes since 2000.
</th></tr>
<tr>
<th> u32
</th>
<th> Padding
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today Forecast
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (12 am to 6 am)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (6 am to 12 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (12 pm to 6 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Today 6 Hour Forecast (6 pm to 12 am)
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today High Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Today Low Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (12 am to 6 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (6 am to 12 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (12 pm to 6 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today 6 Hour Precipitation (6 pm to 12 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Today Wind Direction
</th>
<th> See <a href="#Wind_Directions">#Wind Directions</a> for the values.
</th></tr>
<tr>
<th> u8
</th>
<th> Today Wind Speed in Kilometers per Hour
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Today Wind Speed in Miles Per Hour
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Unknown
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Unknown
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Unknown
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow Forecast
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (12 am to 6 am)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (6 am to 12 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (12 pm to 6 pm)
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Tomorrow 6 Hour Forecast (6 pm to 12 am)
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Celsius
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Celsius Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow High Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Fahrenheit
</th>
<th>
</th></tr>
<tr>
<th> s8
</th>
<th> Tomorrow Low Temperature in Fahrenheit Difference
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (12 am to 6 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (6 am to 12 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (12 pm to 6 pm)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow 6 Hour Precipitation (6 pm to 12 am)
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow Wind Direction
</th>
<th> See <a href="#Wind_Directions">#Wind Directions</a> for the values.
</th></tr>
<tr>
<th> u8
</th>
<th> Tomorrow Wind Speed in Kilometers per Hour
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> UV Index
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Laundry Index
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr>
<tr>
<th> u8
</th>
<th> Pollen Count
</th>
<th> Only used for the Japanese version of this Channel.
</th></tr></table>
<h3><span class="mw-headline" id="Weather_Condition_Codes_Table">Weather Condition Codes Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=7" title="Edit section: Weather Condition Codes Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u16
</th>
<th> Weather Icon Code 1
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Weather Icon Code 2
</th>
<th> See <a href="#Weather_Icons">#Weather Icons</a> for the icons.
</th></tr>
<tr>
<th> u32
</th>
<th> Weather Text Offset
</th>
<th>
</th></tr></table>
<h4><span class="mw-headline" id="Weather_Icons">Weather Icons</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=8" title="Edit section: Weather Icons">edit</a><span class="mw-editsection-bracket">]</span></span></h4>
<h5><span class="mw-headline" id="Japan">Japan</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=9" title="Edit section: Japan">edit</a><span class="mw-editsection-bracket">]</span></span></h5>
<table class="wikitable">

<tr>
<th colspan="2"> Day
</th></tr>
<tr>
<th> Code
</th>
<th> Icon
</th></tr>
<tr>
<th> 0001
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0001.png" />
</th>
<th> 8001
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8001.png" />
</th></tr>
<tr>
<th> 0002
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0002.png" />
</th>
<th> 8002
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8002.png" />
</th></tr>
<tr>
<th> 0003
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0003.png" />
</th>
<th> 8003
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8003.png" />
</th></tr>
<tr>
<th> 0004
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0004.png" />
</th>
<th> 8004
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8004.png" />
</th></tr>
<tr>
<th> 0005
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0005.png" />
</th>
<th> 8005
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8005.png" />
</th></tr>
<tr>
<th> 0006
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0006.png" />
</th>
<th> 8006
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8006.png" />
</th></tr>
<tr>
<th> 0007
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0007.png" />
</th>
<th> 8007
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8007.png" />
</th></tr>
<tr>
<th> 0008
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0008.png" />
</th>
<th> 8008
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8008.png" />
</th></tr>
<tr>
<th> 0009
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0009.png" />
</th>
<th> 8009
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8009.png" />
</th></tr>
<tr>
<th> 000A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000A.png" />
</th>
<th> 800A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000A.png" />
</th></tr>
<tr>
<th> 000B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000B.png" />
</th>
<th> 800B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/800B.png" />
</th></tr>
<tr>
<th> 000C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000C.png" />
</th>
<th> 800C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000C.png" />
</th></tr>
<tr>
<th> 000D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000D.png" />
</th>
<th> 800D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000D.png" />
</th></tr>
<tr>
<th> 000E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000E.png" />
</th>
<th> 800E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000E.png" />
</th></tr>
<tr>
<th> 000F
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/000F.png" />
</th>
<th> 800F
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/800F.png" />
</th></tr>
<tr>
<th> 0010
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0010.png" />
</th>
<th> 8010
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0010.png" />
</th></tr>
<tr>
<th> 0011
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0011.png" />
</th>
<th> 8011
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0011.png" />
</th></tr>
<tr>
<th> 0012
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0012.png" />
</th>
<th> 8012
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0012.png" />
</th></tr>
<tr>
<th> 0013
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0013.png" />
</th>
<th> 80133
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0013.png" />
</th></tr>
<tr>
<th> 0014
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0014.png" />
</th>
<th> 8014
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8014.png" />
</th></tr>
<tr>
<th> 0015
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0015.png" />
</th>
<th> 8015
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0015.png" />
</th></tr>
<tr>
<th> 0016
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0016.png" />
</th>
<th> 8016
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0016.png" />
</th></tr>
<tr>
<th> 0017
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0017.png" />
</th>
<th> 8017
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8017.png" />
</th></tr>
<tr>
<th> 0018
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0018.png" />
</th>
<th> 8018
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0018.png" />
</th></tr>
<tr>
<th> 0019
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0019.png" />
</th>
<th> 8019
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0019.png" />
</th></tr>
<tr>
<th> 001A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001A.png" />
</th>
<th> 801A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001A.png" />
</th></tr>
<tr>
<th> 001B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001B.png" />
</th>
<th> 801B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/801B.png" />
</th></tr>
<tr>
<th> 001C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001C.png" />
</th>
<th> 801C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001C.png" />
</th></tr>
<tr>
<th> 001D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001D.png" />
</th>
<th> 801D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/801D.png" />
</th></tr>
<tr>
<th> 001E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001E.png" />
</th>
<th> 801E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001E.png" />
</th></tr>
<tr>
<th> 001F
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001F.png" />
</th>
<th> 801F
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/001F.png" />
</th></tr>
<tr>
<th> 0020
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0020.png" />
</th>
<th> 8020
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0020.png" />
</th></tr>
<tr>
<th> 0021
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0021.png" />
</th>
<th> 8021
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0021.png" />
</th></tr></table>
<h5><span class="mw-headline" id="International">International</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=10" title="Edit section: International">edit</a><span class="mw-editsection-bracket">]</span></span></h5>
<table class="wikitable">

<tr>
<th colspan="2"> Day
</th>
<th colspan="2"> Night
</th></tr>
<tr>
<th> Code
</th>
<th> Icon
</th>
<th> Code
</th>
<th> Icon
</th></tr>
<tr>
<th> 0065
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0065.png" />
</th>
<th> 8065
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8065.png" />
</th></tr>
<tr>
<th> 0066
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0066.png" />
</th>
<th> 8066
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8066.png" />
</th></tr>
<tr>
<th> 0067
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0067.png" />
</th>
<th> 8067
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8067.png" />
</th></tr>
<tr>
<th> 0068
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0068.png" />
</th>
<th> 8068
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8068.png" />
</th></tr>
<tr>
<th> 0069
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0069.png" />
</th>
<th> 8069
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8069.png" />
</th></tr>
<tr>
<th> 006A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006A.png" />
</th>
<th> 806A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006A.png" />
</th></tr>
<tr>
<th> 006B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006B.png" />
</th>
<th> 806B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/806B.png" />
</th></tr>
<tr>
<th> 006C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006C.png" />
</th>
<th> 806C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006C.png" />
</th></tr>
<tr>
<th> 006D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006D.png" />
</th>
<th> 806D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006D.png" />
</th></tr>
<tr>
<th> 006E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006E.png" />
</th>
<th> 806E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006E.png" />
</th></tr>
<tr>
<th> 006F
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006F.png" />
</th>
<th> 806F
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/006F.png" />
</th></tr>
<tr>
<th> 0070
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0070.png" />
</th>
<th> 8070
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8070.png" />
</th></tr>
<tr>
<th> 0071
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0071.png" />
</th>
<th> 8071
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0071.png" />
</th></tr>
<tr>
<th> 0072
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0072.png" />
</th>
<th> 8072
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0072.png" />
</th></tr>
<tr>
<th> 0073
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0073.png" />
</th>
<th> 8073
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0073.png" />
</th></tr>
<tr>
<th> 0074
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0074.png" />
</th>
<th> 8074
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0074.png" />
</th></tr>
<tr>
<th> 0075
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0075.png" />
</th>
<th> 8075
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/8075.png" />
</th></tr>
<tr>
<th> 0076
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0076.png" />
</th>
<th> 8076
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0076.png" />
</th></tr>
<tr>
<th> 0077
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0077.png" />
</th>
<th> 8077
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0077.png" />
</th></tr>
<tr>
<th> 0078
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0078.png" />
</th>
<th> 8078
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0078.png" />
</th></tr>
<tr>
<th> 0079
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0079.png" />
</th>
<th> 8079
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/0079.png" />
</th></tr>
<tr>
<th> 007A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007A.png" />
</th>
<th> 807A
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007A.png" />
</th></tr>
<tr>
<th> 007B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007B.png" />
</th>
<th> 807B
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007B.png" />
</th></tr>
<tr>
<th> 007C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007C.png" />
</th>
<th> 807C
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007C.png" />
</th></tr>
<tr>
<th> 007D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007D.png" />
</th>
</th>
<th> 807D
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007D.png" />
</th></tr>
<tr>
<th> 007E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007E.png" />
</th>
<th> 807E
</th>
<th> <img src="https://rc24.xyz/images/forecast_images/007E.png" />
</th></tr></table>
<h3><span class="mw-headline" id="UV_Index_Table">UV Index Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=11" title="Edit section: UV Index Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u32 (little endian)
</th>
<th> UV Index Code
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> UV Index Text Offset
</th>
<th>
</th></tr></table>
<h3><span class="mw-headline" id="Laundry_Index_Table">Laundry Index Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=12" title="Edit section: Laundry Index Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u32 (little endian)
</th>
<th> Laundry Index Code
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Laundry Index Text Offset
</th>
<th>
</th></tr></table>
<h3><span class="mw-headline" id="Pollen_Count_Table">Pollen Count Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=13" title="Edit section: Pollen Count Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u32 (little endian)
</th>
<th> Pollen Count Code
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Pollen Count Text Offset
</th>
<th>
</th></tr></table>
<h3><span class="mw-headline" id="Location_Table">Location Table</span><span class="mw-editsection"><span class="mw-editsection-bracket">[</span><a href="/index.php?title=Forecast_Channel&amp;action=edit&amp;section=14" title="Edit section: Location Table">edit</a><span class="mw-editsection-bracket">]</span></span></h3>
<table class="wikitable">

<tr>
<th scope="col"> Data Type
</th>
<th scope="col"> Name
</th>
<th scope="col"> Notes
</th></tr>
<tr>
<th> u8
</th>
<th> Country Code
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Region Code
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Location Code
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> City Text Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Region Text Offset
</th>
<th>
</th></tr>
<tr>
<th> u32
</th>
<th> Country Text Offset
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Latitude Coordinates
</th>
<th> Coordinates work by taking normal longitude or latitude and then taking the degrees of a full circle (360) and dividing it by 65536 (Maximum value an unsigned 16 bit integer can store). This will give you about 0.0055. Now, take 65536 (Maximum value an unsigned 16 bit integer can store), subtract the longitude or latitude divided by 0.0055 and then you have the coordinates the Globe uses.
</th></tr>
<tr>
<th> u16
</th>
<th> Longitude Coordinates
</th>
<th> Coordinates work by taking normal longitude or latitude and then taking the degrees of a full circle (360) and dividing it by 65536 (Maximum value an unsigned 16 bit integer can store). This will give you about 0.0055. Now, take 65536 (Maximum value an unsigned 16 bit integer can store), subtract the longitude or latitude divided by 0.0055 and then you have the coordinates the Globe uses.
</th></tr>
<tr>
<th> u8
</th>
<th> Location Zoom 1
</th>
<th>
</th></tr>
<tr>
<th> u8
</th>
<th> Location Zoom 2
</th>
<th>
</th></tr>
<tr>
<th> u16
</th>
<th> Unknown
</th>
<th>
</th></tr></table>