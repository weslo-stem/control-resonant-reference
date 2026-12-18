# Body and Face
<br>
{% set reader = pd_read_csv("tables/cosmetics.csv") %}
{% for i1, row in reader[reader["Category"]=="Body and Face"].iterrows() -%}
<h2 id='{{row["Name"].replace(" ", "-").replace("'", "").lower()}}-header'>{{row["Name"]}}</h2>
<h5><i>{{row["Description"]}}</i></h5>
<div class="generic-infobox cosmetic-container" id='{{row["Name"].replace(" ", "-").replace("'", "").lower()}}' style="margin-bottom: 2rem">

{% set colors = row["Colors"] | from_json %}
<div class="cosmetic-images-container" style="display:flex; justify-content:center; position: relative">
{%- if row['Game Ver'] != "Base/1.4.2" -%}
    <p style="font-size:12px ; position: absolute; top: 0px; right: 0px;">[Ver {{row['Game Ver']}}]</p>
{%- endif -%}
{%- for x,theme in colors.items() -%}
	{%- if loop.index==1 -%}

		<img class='cosmetic-selected' id='{{row["Name"].replace(" ", "-").replace("'", "").lower()}}-{{x.lower().replace(" ", "")}}' src='/control-resonant-reference/images/player_outfit/{{theme["full"]}}'/>

	{%- else -%}

		<img class='cosmetic-unselected' id='{{row["Name"].replace(" ", "-").replace("'", "").lower()}}-{{x.lower().replace(" ", "")}}' src='/control-resonant-reference/images/player_outfit/{{theme["full"]}}'/>

	{%- endif -%}
{%- endfor -%}
<br>
{%- if colors | length  > 1 -%}
<p id="{{row["Name"].replace(" ", "-").replace("'", "").lower()}}-selected">Default</p><br>
{%- endif -%}
</div>

<div class="material-color-container">

{%- for x,theme in colors.items() -%}
	{%- if 'material' in theme -%}
		{%- if loop.index==1 -%}

			<img themename='{{x}}' class="material-color color-selected" id='{{row["Name"].replace(" ", "-").replace("'", "").lower()}}-{{x.lower().replace(" ", "")}}-material' src='/control-resonant-reference/images/player_outfit/{{theme["material"]}}'/>
		
		{%- else -%}

			<img themename='{{x}}' class="material-color" id='{{row["Name"].replace(" ", "-").replace("'", "").lower()}}-{{x.lower().replace(" ", "")}}-material' src='/control-resonant-reference/images/player_outfit/{{theme["material"]}}'/>
		
		{%- endif -%}
	{%- endif -%}
{%- endfor -%}

</div>
<div style="text-align: center;">
<br>
<div class="vtable" style=" padding: 10px; width:100%; overflow-x:auto;">
<table class="table table-striped table-hover" style="margin:0px; padding: 10px; width:100%; overflow-x:auto;">
<tbody>
<tr>
<th scope="row" style="background-color: var(--shadow-grey)"><b>Unlock</b></th>
<td>
{{row['Unlock']}}
</td>
</tr>
</tbody>
</table>
</div>
</div>
</div>

{%- endfor -%}