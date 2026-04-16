

# NotificationRuleItemResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**ruleId** | **String** |  |  [optional] |
|**conditionId** | **String** |  |  [optional] |
|**expressionMode** | [**ExpressionModeEnum**](#ExpressionModeEnum) | Expression mode. Possible values: string, expressions |  [optional] |
|**expressionContent** | **String** |  |  [optional] |
|**operator** | [**OperatorEnum**](#OperatorEnum) | Operator type. Possible values: &gt;, &gt;&#x3D;, &lt;, &lt;&#x3D;, &#x3D;, !&#x3D;, [] |  [optional] |
|**value** | **String** |  |  [optional] |
|**objectId** | **String** |  |  [optional] |



## Enum: ExpressionModeEnum

| Name | Value |
|---- | -----|
| STRING | &quot;string&quot; |
| EXPRESSIONS | &quot;expressions&quot; |



## Enum: OperatorEnum

| Name | Value |
|---- | -----|
| GREATER_THAN | &quot;&gt;&quot; |
| GREATER_THAN_OR_EQUAL_TO | &quot;&gt;&#x3D;&quot; |
| LESS_THAN | &quot;&lt;&quot; |
| LESS_THAN_OR_EQUAL_TO | &quot;&lt;&#x3D;&quot; |
| EQUAL | &quot;&#x3D;&quot; |
| NOT_EQUAL | &quot;!&#x3D;&quot; |
| u | &quot;[]&quot; |



