{% assign table_data = [
	{data: site.data.ES_Subscription_GreenField, heading: "ES_Subscription_GreenField data"},
	{data: site.data.ES_Subscription_BrownField, heading: "ES_Subscription_BrownField data"},
	{data: site.data.East_US_Subscription_GreenField, heading: "ES_Subscription_GreenField data"},
	
]%}
{% for doc in table_data %}
<h3>{{ doc.heading }}</h3>
<table>
    <tr>
        <td>
            <table style="white-space:nowrap;font-size:12px">
                <thead>
                    <tr>
                        <th class="colored-heading">DC_Region</th>
                        <th class="colored-heading">Subscription</th>
            		<th class="colored-heading">Vnet</th>
                        <th class="colored-heading">CIDR</th>
                        <th class="colored-heading">Master_Subnet</th>
	                <th class="colored-heading">CIDR</th>
                        <th class="colored-heading">Worker_Subnet</th>
                        <th class="colored-heading">CIDR</th>
                    </tr>
                </thead>
                <tbody>
                    {% for member in doc.data %}
	
                    <tr>
                     
                        <td class="colored-data1">{{ member.DC_Region }}</td>
           	        <td class="colored-data1">{{ member.Subscription }}</td>
                        <td class="colored-data1">{{ member.Vnet }}</td>
                        <td class="colored-data1">{{ member.CIDR }}</td>
			<td class="colored-data1">{{ member.Master_Subnet }}</td>
                        <td class="colored-data1">{{ member.CIDR }}</td>
                        <td class="colored-data1">{{ member.Worker_Subnet }}</td>
                        <td class="colored-data1">{{ member.CIDR }}</td>
                    </tr>
                    {% endfor %}
                </tbody>
            </table>
        </td>
    </tr>
</table>
{% endfor %}
