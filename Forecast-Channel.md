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
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0001.png" class="image"><img alt="ForecastChannel-0001.png" src="https://devwiki.rc24.xyz/images/6/69/ForecastChannel-0001.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0002
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0002.png" class="image"><img alt="ForecastChannel-0002.png" src="https://devwiki.rc24.xyz/images/6/6e/ForecastChannel-0002.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0003
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0003.png" class="image"><img alt="ForecastChannel-0003.png" src="https://devwiki.rc24.xyz/images/a/ac/ForecastChannel-0003.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0004
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0004.png" class="image"><img alt="ForecastChannel-0004.png" src="https://devwiki.rc24.xyz/images/f/f6/ForecastChannel-0004.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0005
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0005.png" class="image"><img alt="ForecastChannel-0005.png" src="https://devwiki.rc24.xyz/images/a/af/ForecastChannel-0005.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0006
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0006.png" class="image"><img alt="ForecastChannel-0006.png" src="https://devwiki.rc24.xyz/images/3/38/ForecastChannel-0006.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0007
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0007.png" class="image"><img alt="ForecastChannel-0007.png" src="https://devwiki.rc24.xyz/images/9/97/ForecastChannel-0007.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0008
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0008.png" class="image"><img alt="ForecastChannel-0008.png" src="https://devwiki.rc24.xyz/images/a/ab/ForecastChannel-0008.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0009
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0009.png" class="image"><img alt="ForecastChannel-0009.png" src="https://devwiki.rc24.xyz/images/e/eb/ForecastChannel-0009.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 000A
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-000A.png" class="image"><img alt="ForecastChannel-000A.png" src="https://devwiki.rc24.xyz/images/5/52/ForecastChannel-000A.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 000B
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-000B.png" class="image"><img alt="ForecastChannel-000B.png" src="https://devwiki.rc24.xyz/images/b/ba/ForecastChannel-000B.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 000C
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-000C.png" class="image"><img alt="ForecastChannel-000C.png" src="https://devwiki.rc24.xyz/images/f/f7/ForecastChannel-000C.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 000D
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-000D.png" class="image"><img alt="ForecastChannel-000D.png" src="https://devwiki.rc24.xyz/images/2/2e/ForecastChannel-000D.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 000E
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-000E.png" class="image"><img alt="ForecastChannel-000E.png" src="https://devwiki.rc24.xyz/images/5/50/ForecastChannel-000E.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 000F
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-000F.png" class="image"><img alt="ForecastChannel-000F.png" src="https://devwiki.rc24.xyz/images/b/b2/ForecastChannel-000F.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0010
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0010.png" class="image"><img alt="ForecastChannel-0010.png" src="https://devwiki.rc24.xyz/images/2/2c/ForecastChannel-0010.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0011
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0011.png" class="image"><img alt="ForecastChannel-0011.png" src="https://devwiki.rc24.xyz/images/7/73/ForecastChannel-0011.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0012
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0012.png" class="image"><img alt="ForecastChannel-0012.png" src="https://devwiki.rc24.xyz/images/d/d7/ForecastChannel-0012.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0013
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0013.png" class="image"><img alt="ForecastChannel-0013.png" src="https://devwiki.rc24.xyz/images/2/2a/ForecastChannel-0013.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0014
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0014.png" class="image"><img alt="ForecastChannel-0014.png" src="https://devwiki.rc24.xyz/images/5/5b/ForecastChannel-0014.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0015
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0015.png" class="image"><img alt="ForecastChannel-0015.png" src="https://devwiki.rc24.xyz/images/0/0e/ForecastChannel-0015.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0016
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0016.png" class="image"><img alt="ForecastChannel-0016.png" src="https://devwiki.rc24.xyz/images/d/d5/ForecastChannel-0016.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0017
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0017.png" class="image"><img alt="ForecastChannel-0017.png" src="https://devwiki.rc24.xyz/images/9/90/ForecastChannel-0017.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0018
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0018.png" class="image"><img alt="ForecastChannel-0018.png" src="https://devwiki.rc24.xyz/images/9/9e/ForecastChannel-0018.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0019
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0019.png" class="image"><img alt="ForecastChannel-0019.png" src="https://devwiki.rc24.xyz/images/e/e5/ForecastChannel-0019.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 001A
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-001A.png" class="image"><img alt="ForecastChannel-001A.png" src="https://devwiki.rc24.xyz/images/1/10/ForecastChannel-001A.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 001B
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-001B.png" class="image"><img alt="ForecastChannel-001B.png" src="https://devwiki.rc24.xyz/images/f/f0/ForecastChannel-001B.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 001C
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-001C.png" class="image"><img alt="ForecastChannel-001C.png" src="https://devwiki.rc24.xyz/images/3/34/ForecastChannel-001C.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 001D
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-001D.png" class="image"><img alt="ForecastChannel-001D.png" src="https://devwiki.rc24.xyz/images/b/b9/ForecastChannel-001D.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 001E
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-001E.png" class="image"><img alt="ForecastChannel-001E.png" src="https://devwiki.rc24.xyz/images/4/48/ForecastChannel-001E.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 001F
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-001F.png" class="image"><img alt="ForecastChannel-001F.png" src="https://devwiki.rc24.xyz/images/b/b3/ForecastChannel-001F.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0020
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0020.png" class="image"><img alt="ForecastChannel-0020.png" src="https://devwiki.rc24.xyz/images/7/7e/ForecastChannel-0020.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0021
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0021.png" class="image"><img alt="ForecastChannel-0021.png" src="https://devwiki.rc24.xyz/images/7/74/ForecastChannel-0021.png" width="283" height="149" /></a>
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
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0065.png" class="image"><img alt="ForecastChannel-0065.png" src="https://devwiki.rc24.xyz/images/a/aa/ForecastChannel-0065.png" width="283" height="149" /></a>
</th>
<th> 8065
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8065.png" class="image"><img alt="ForecastChannel-8065.png" src="https://devwiki.rc24.xyz/images/5/52/ForecastChannel-8065.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0066
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0066.png" class="image"><img alt="ForecastChannel-0066.png" src="https://devwiki.rc24.xyz/images/2/2d/ForecastChannel-0066.png" width="283" height="149" /></a>
</th>
<th> 8066
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8066.png" class="image"><img alt="ForecastChannel-8066.png" src="https://devwiki.rc24.xyz/images/8/86/ForecastChannel-8066.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0067
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0067.png" class="image"><img alt="ForecastChannel-0067.png" src="https://devwiki.rc24.xyz/images/1/17/ForecastChannel-0067.png" width="283" height="149" /></a>
</th>
<th> 8067
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8067.png" class="image"><img alt="ForecastChannel-8067.png" src="https://devwiki.rc24.xyz/images/5/57/ForecastChannel-8067.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0068
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0068.png" class="image"><img alt="ForecastChannel-0068.png" src="https://devwiki.rc24.xyz/images/6/64/ForecastChannel-0068.png" width="283" height="149" /></a>
</th>
<th> 8068
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8068.png" class="image"><img alt="ForecastChannel-8068.png" src="https://devwiki.rc24.xyz/images/f/f6/ForecastChannel-8068.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0069
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0069.png" class="image"><img alt="ForecastChannel-0069.png" src="https://devwiki.rc24.xyz/images/a/ad/ForecastChannel-0069.png" width="283" height="149" /></a>
</th>
<th> 8069
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8069.png" class="image"><img alt="ForecastChannel-8069.png" src="https://devwiki.rc24.xyz/images/5/5b/ForecastChannel-8069.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 006A
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-006A.png" class="image"><img alt="ForecastChannel-006A.png" src="https://devwiki.rc24.xyz/images/c/c1/ForecastChannel-006A.png" width="283" height="149" /></a>
</th>
<th> 806A
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-806A.png" class="image"><img alt="ForecastChannel-806A.png" src="https://devwiki.rc24.xyz/images/b/bd/ForecastChannel-806A.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 006B
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-006B.png" class="image"><img alt="ForecastChannel-006B.png" src="https://devwiki.rc24.xyz/images/8/80/ForecastChannel-006B.png" width="283" height="149" /></a>
</th>
<th> 806B
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-806B.png" class="image"><img alt="ForecastChannel-806B.png" src="https://devwiki.rc24.xyz/images/3/32/ForecastChannel-806B.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 006C
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-006C.png" class="image"><img alt="ForecastChannel-006C.png" src="https://devwiki.rc24.xyz/images/3/32/ForecastChannel-006C.png" width="283" height="149" /></a>
</th>
<th> 806C
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-806C.png" class="image"><img alt="ForecastChannel-806C.png" src="https://devwiki.rc24.xyz/images/9/95/ForecastChannel-806C.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 006D
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-006D.png" class="image"><img alt="ForecastChannel-006D.png" src="https://devwiki.rc24.xyz/images/3/33/ForecastChannel-006D.png" width="283" height="149" /></a>
</th>
<th> 806D
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-806D.png" class="image"><img alt="ForecastChannel-806D.png" src="https://devwiki.rc24.xyz/images/5/59/ForecastChannel-806D.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 006E
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-006E.png" class="image"><img alt="ForecastChannel-006E.png" src="https://devwiki.rc24.xyz/images/7/71/ForecastChannel-006E.png" width="283" height="149" /></a>
</th>
<th> 806E
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-806E.png" class="image"><img alt="ForecastChannel-806E.png" src="https://devwiki.rc24.xyz/images/3/3e/ForecastChannel-806E.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 006F
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-006F.png" class="image"><img alt="ForecastChannel-006F.png" src="https://devwiki.rc24.xyz/images/d/d6/ForecastChannel-006F.png" width="283" height="149" /></a>
</th>
<th> 806F
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-806F.png" class="image"><img alt="ForecastChannel-806F.png" src="https://devwiki.rc24.xyz/images/8/87/ForecastChannel-806F.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0070
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0070.png" class="image"><img alt="ForecastChannel-0070.png" src="https://devwiki.rc24.xyz/images/7/71/ForecastChannel-0070.png" width="283" height="149" /></a>
</th>
<th> 8070
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8070.png" class="image"><img alt="ForecastChannel-8070.png" src="https://devwiki.rc24.xyz/images/7/71/ForecastChannel-8070.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0071
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0071.png" class="image"><img alt="ForecastChannel-0071.png" src="https://devwiki.rc24.xyz/images/6/6d/ForecastChannel-0071.png" width="283" height="149" /></a>
</th>
<th> 8071
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8071.png" class="image"><img alt="ForecastChannel-8071.png" src="https://devwiki.rc24.xyz/images/0/04/ForecastChannel-8071.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0072
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0072.png" class="image"><img alt="ForecastChannel-0072.png" src="https://devwiki.rc24.xyz/images/d/d2/ForecastChannel-0072.png" width="283" height="149" /></a>
</th>
<th> 8072
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8072.png" class="image"><img alt="ForecastChannel-8072.png" src="https://devwiki.rc24.xyz/images/f/f9/ForecastChannel-8072.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0073
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-007E.png" class="image"><img alt="ForecastChannel-007E.png" src="https://devwiki.rc24.xyz/images/2/28/ForecastChannel-007E.png" width="283" height="149" /></a>
</th>
<th> 8073
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-807E.png" class="image"><img alt="ForecastChannel-807E.png" src="https://devwiki.rc24.xyz/images/4/43/ForecastChannel-807E.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0074
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0074.png" class="image"><img alt="ForecastChannel-0074.png" src="https://devwiki.rc24.xyz/images/f/fc/ForecastChannel-0074.png" width="283" height="149" /></a>
</th>
<th> 8074
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8074.png" class="image"><img alt="ForecastChannel-8074.png" src="https://devwiki.rc24.xyz/images/c/c4/ForecastChannel-8074.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0075
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0075.png" class="image"><img alt="ForecastChannel-0075.png" src="https://devwiki.rc24.xyz/images/7/79/ForecastChannel-0075.png" width="283" height="149" /></a>
</th>
<th> 8075
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8075.png" class="image"><img alt="ForecastChannel-8075.png" src="https://devwiki.rc24.xyz/images/9/90/ForecastChannel-8075.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0076
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0076.png" class="image"><img alt="ForecastChannel-0076.png" src="https://devwiki.rc24.xyz/images/e/ef/ForecastChannel-0076.png" width="283" height="149" /></a>
</th>
<th> 8076
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8076.png" class="image"><img alt="ForecastChannel-8076.png" src="https://devwiki.rc24.xyz/images/4/42/ForecastChannel-8076.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0077
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0077.png" class="image"><img alt="ForecastChannel-0077.png" src="https://devwiki.rc24.xyz/images/6/63/ForecastChannel-0077.png" width="283" height="149" /></a>
</th>
<th> 8077
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8077.png" class="image"><img alt="ForecastChannel-8077.png" src="https://devwiki.rc24.xyz/images/4/4a/ForecastChannel-8077.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0078
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0078.png" class="image"><img alt="ForecastChannel-0078.png" src="https://devwiki.rc24.xyz/images/a/a6/ForecastChannel-0078.png" width="283" height="149" /></a>
</th>
<th> 8078
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8078.png" class="image"><img alt="ForecastChannel-8078.png" src="https://devwiki.rc24.xyz/images/7/75/ForecastChannel-8078.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 0079
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-0079.png" class="image"><img alt="ForecastChannel-0079.png" src="https://devwiki.rc24.xyz/images/3/3f/ForecastChannel-0079.png" width="283" height="149" /></a>
</th>
<th> 8079
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-8079.png" class="image"><img alt="ForecastChannel-8079.png" src="https://devwiki.rc24.xyz/images/b/b8/ForecastChannel-8079.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 007A
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-007A.png" class="image"><img alt="ForecastChannel-007A.png" src="https://devwiki.rc24.xyz/images/f/f3/ForecastChannel-007A.png" width="283" height="149" /></a>
</th>
<th> 807A
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-807A.png" class="image"><img alt="ForecastChannel-807A.png" src="https://devwiki.rc24.xyz/images/9/9f/ForecastChannel-807A.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 007B
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-007B.png" class="image"><img alt="ForecastChannel-007B.png" src="https://devwiki.rc24.xyz/images/3/3c/ForecastChannel-007B.png" width="283" height="149" /></a>
</th>
<th> 807B
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-807B.png" class="image"><img alt="ForecastChannel-807B.png" src="https://devwiki.rc24.xyz/images/b/b1/ForecastChannel-807B.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 007C
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-007C.png" class="image"><img alt="ForecastChannel-007C.png" src="https://devwiki.rc24.xyz/images/7/7b/ForecastChannel-007C.png" width="283" height="149" /></a>
</th>
<th> 807C
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-807C.png" class="image"><img alt="ForecastChannel-807C.png" src="https://devwiki.rc24.xyz/images/8/85/ForecastChannel-807C.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 007D
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-007D.png" class="image"><img alt="ForecastChannel-007D.png" src="https://devwiki.rc24.xyz/images/c/c4/ForecastChannel-007D.png" width="283" height="149" /></a>
</th>
<th> 807D
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-807D.png" class="image"><img alt="ForecastChannel-807D.png" src="https://devwiki.rc24.xyz/images/d/d9/ForecastChannel-807D.png" width="283" height="149" /></a>
</th></tr>
<tr>
<th> 007E
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-007E.png" class="image"><img alt="ForecastChannel-007E.png" src="https://devwiki.rc24.xyz/images/2/28/ForecastChannel-007E.png" width="283" height="149" /></a>
</th>
<th> 807E
</th>
<th> <a href="https://riiconnect24.nethttps://devwiki.rc24.xyz/images/devwiki/ForecastChannel-807E.png" class="image"><img alt="ForecastChannel-807E.png" src="https://devwiki.rc24.xyz/images/4/43/ForecastChannel-807E.png" width="283" height="149" /></a>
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