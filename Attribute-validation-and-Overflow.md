This table lists how overflow is "encoded" in the POCO model, and which validator will catch the error.

|Kind of error|How encoded|Detected by(*)|
|---|---|---|
|Incorrect primitive value|Incorrect value is stored in primitive's ObjectValue|ValidateObjectValue()|
|Expected primitive, got object|(Dynamic)object is stored in primitive's ObjectValue|ValidateObjectValue()|
|Expected object, got primitive| | | | |
|Expected single, got array| | | | |
|Expected array, got single|Stored as a single element in the list?|Detected by the parser|
|Choice where no choice allowed|Added as unknown element to overflow|See Unknown element below|
|Invalid choice type|Property is set to the value|AllowedTypes attribute|
|Unknown choice type|Property is set to a DynamicDataType value|AllowedTypes attribute|
|Unknown resource type|Property is set to a DynamicResource value|?|
|Unknown element|Value is added to the overflow dictionary|Just because it is in the dictionary...detected in ValidateObject()|

(*) The property's getter (except for JsonValue) also detects it, and throws.

