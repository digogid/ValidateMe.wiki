ValidateMe is not only a validation lib. It also has a notification center. 
When you use any extension method that ValidateMe offers and do not set the first parameter as false, once a validation fails, ValidateMe will generate an error message. There's a default error message for every single validation on it.

Once a validation fails and the message is created. Everytime you need to retrieve the messages, you just need to call

`Notification.Get()`

<h2>Get Method</h2>

Get method will return all error messages generated until the moment it is called. It receives a single parameter called <i>clearAfterGet</i> that will clear the error message stack after return. If you do not want it to clear, just pass <i>false</i> as parameter.

`Notification.Get(false)`

In any of the cases above, a <i><pre>IReadOnlyList<string></pre></i> is returned. Each item of the list consists in "Code: Message" structure. 

<h2>Support Properties</h2>

If you do not want to retrive the messages and just know if has occurred any error while validating, you can use <i>Count</i> that will return the number of errors or <i>HasErrors</i> that will return a boolean whether has errors.

<h2>Messages</h2>

By default, ValidateMe has one error message for each validation that fails. But, if you want to change the messages it is possible.
You can create your own error messages by generating a JSON file and set it on <b>Error</b> class in its <i>SetPath(string file)</i> static method.
Your JSON must be in the following structure:

<code>
{
    "MessageTitle": "New message"
}
</code>

In the following table you can check all messages title, content and code.

<table>
	<thead>
		<tr>
			<th>Title</th>
			<th>Type</th>
			<th>Content</th>
			<th>Code</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>HasNoValue</td>
			<td>General</td>
			<td>{0} is required</td>
			<td>1001</td>
		</tr>
		<tr>
			<td>IsNotGreaterThan</td>
			<td>String/Numeric</td>
			<td>{0} must be greater than {1} {2}</td>
			<td>1002</td>
		</tr>
		<tr>
			<td>IsNotSmallerThan</td>
			<td>String/Numeric</td>
			<td>{0} must be smaller than {1} {2}</td>
			<td>1003</td>
		</tr>
		<tr>
			<td>Misformatted</td>
			<td>String</td>
			<td>{0} is not well formatted</td>
			<td>1101</td>
		</tr>
		<tr>
			<td>IsNotAlphabetic</td>
			<td>String</td>
			<td>{0} must contains only letters</td>
			<td>1102</td>
		</tr>
		<tr>
			<td>IsNotNumeric</td>
			<td>String</td>
			<td>{0} must contains only numbers</td>
			<td>1103</td>
		</tr>
		<tr>
			<td>IsNotAlphanumeric</td>
			<td>String</td>
			<td>{0} must contains at least one letter and one number</td>
			<td>1104</td>
		</tr>
		<tr>
			<td>IsNotEmail</td>
			<td>String</td>
			<td>{0} is not a valid email</td>
			<td>1105</td>
		</tr>
		<tr>
			<td>IsNotGuid</td>
			<td>String</td>
			<td>{0} must be in Guid format</td>
			<td>1106</td>
		</tr>
		<tr>
			<td>IsNotSafe</td>
			<td>String</td>
			<td>{0} does not match our security patterns</td>
			<td>1107</td>
		</tr>
		<tr>
			<td>HasNotExactLength</td>
			<td>String</td>
			<td>{0} must has exactly {1} characters</td>
			<td>1108</td>
		</tr>
		<tr>
			<td>HasNoSpecialCharacters</td>
			<td>String</td>
			<td>{0} does not contains any special character</td>
			<td>1109</td>
		</tr>
		<tr>
			<td>HasNotMinimumWords</td>
			<td>String</td>
			<td>{0} must contains at least {1} words</td>
			<td>1110</td>
		</tr>
		<tr>
			<td>IsNotInPast</td>
			<td>DateTime</td>
			<td>{0} must be in the pas</td>
			<td>1201</td>
		</tr>
		<tr>
			<td>IsNotInFuture</td>
			<td>DateTime</td>
			<td>{0} must be in the future</td>
			<td>1202</td>
		</tr>
		<tr>
			<td>IsNotToday</td>
			<td>DateTime</td>
			<td>{0} must be today</td>
			<td>1203</td>
		</tr>
		<tr>
			<td>IsNotYesterday</td>
			<td>DateTime</td>
			<td>{0} must be yesterday</td>
			<td>1204</td>
		</tr>
		<tr>
			<td>IsNotTomorrow</td>
			<td>DateTime</td>
			<td>{0} must be tomorrow</td>
			<td>1205</td>
		</tr>
		<tr>
			<td>IsNotInLast365Days</td>
			<td>DateTime</td>
			<td>{0} must be in the last 365 days</td>
			<td>1206</td>
		</tr>
		<tr>
			<td>IsNotInNext365Days</td>
			<td>DateTime</td>
			<td>{0} must be in the next 365 days</td>
			<td>1207</td>
		</tr>
		<tr>
			<td>IsNotDawn</td>
			<td>DateTime</td>
			<td>{0} must be dawn</td>
			<td>1208</td>
		</tr>
		<tr>
			<td>IsNotMorning</td>
			<td>DateTime</td>
			<td>{0} must be morning</td>
			<td>1209</td>
		</tr>
		<tr>
			<td>IsNotAfternoon</td>
			<td>DateTime</td>
			<td>{0} must be afternoon</td>
			<td>1210</td>
		</tr>
		<tr>
			<td>IsNotEvening</td>
			<td>Numeric</td>
			<td>{0} must be evening</td>
			<td>1211</td>
		</tr>
		<tr>
			<td>IsNotLeapYear</td>
			<td>DateTime</td>
			<td>{0} must be a leap year</td>
			<td>1212</td>
		</tr>
		<tr>
			<td>IsNotMoreRecentThan</td>
			<td>DateTime</td>
			<td>{0} must be more recent than {1}</td>
			<td>1213</td>
		</tr>
		<tr>
			<td>IsNotOlderThan</td>
			<td>DateTime</td>
			<td>{0} must be older than {1</td>
			<td>1214</td>
		</tr>
		<tr>
			<td>IsNotWeekday</td>
			<td>DateTime</td>
			<td>{0} must be weekday</td>
			<td>1215</td>
		</tr>
		<tr>
			<td>IsNotWeekend</td>
			<td>DateTime</td>
			<td>{0} must be weekend</td>
			<td>1216</td>
		</tr>
		<tr>
			<td>HasNotEnoughYears</td>
			<td>DateTime</td>
			<td>{0} must has at least {1} years until now</td>
			<td>1217</td>
		</tr>
		<tr>
			<td>HasMoreThanNeededYears</td>
			<td>DateTime</td>
			<td>{0} must has up to {1} years</td>
			<td>1218</td>
		</tr>
		<tr>
			<td>HasNotEnoughDays</td>
			<td>DateTime</td>
			<td>{0} must has at least {1} days until now</td>
			<td>1219</td>
		</tr>
		<tr>
			<td>HasMoreThanNeededDays</td>
			<td>DateTime</td>
			<td>{0} must has up to {1} days</td>
			<td>1220</td>
		</tr>
		<tr>
			<td>IsNotPositive</td>
			<td>Numeric</td>
			<td>{0} must be a positive number</td>
			<td>1301</td>
		</tr>
		<tr>
			<td>IsNotNegative</td>
			<td>Numeric</td>
			<td>{0} must be a negative number</td>
			<td>1302</td>
		</tr>
		<tr>
			<td>IsNotZero</td>
			<td>Numeric</td>
			<td>{0} must be zero</td>
			<td>1303</td>
		</tr>
		<tr>
			<td>IsNotEven</td>
			<td>Numeric</td>
			<td>{0} must be even</td>
			<td>1304</td>
		</tr>
		<tr>
			<td>IsNotOdd</td>
			<td>Numeric</td>
			<td>{0} must be odd</td>
			<td>1305</td>
		</tr>
		<tr>
			<td>IsNotEqual</td>
			<td>Numeric</td>
			<td>{0} must be equals to {1}</td>
			<td>1306</td>
		</tr>
		<tr>
			<td>IsNotInLast24Hours</td>
			<td>TimeSpan</td>
			<td>{0} must be in last 24 hours</td>
			<td>1401</td>
		</tr>
		<tr>
			<td>IsNotInNext24Hours</td>
			<td>TimeSpan</td>
			<td>{0} must be in next 24 hours</td>
			<td>1402</td>
		</tr>
		<tr>
			<td>IncorrectType*</td>
			<td>Nullable types</td>
			<td>{0} was expected. Got {1} instead.</td>
			<td> --- </td>
		</tr>
	</tbody>
</table>

<p>* This message is not returned to Notification message stack. Instead it throws an exception, since it validates the type - which is developer responsability - and not its content.</p>
