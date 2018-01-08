<table>
	<thead>
		<tr>
			<th>
				Extension Method
			</th>
			<th>
				Description
			</th>
			<th>
				Parameters
			</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>
				MustHasValue
			</td>
			<td>
				Checks if string has value
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeGreaterThan
			</td>
			<td>
				Checks if string is greater than the specified length
			</td>
			<td>
				<p><i>int length</i>: Value that will be the reference for the string's length </p>
			</td>
		</tr>
		<tr>
			<td>
				MustBeSmallerThan
			</td>
			<td>
				Checks if string is smaller than the specified length
			</td>
			<td>
				<p><i>int length</i>: Value that will be the reference for the string's length </p>
			</td>
		</tr>
		<tr>
			<td>
				MustBeExactLength
			</td>
			<td>
				Checks if string has the exact required length
			</td>
			<td>
				<p><i>int length</i>: Value that will be the reference for the string's length </p>
			</td>
		</tr>
		<tr>
			<td>
				MustBeAlphabetic
			</td>
			<td>
				Checks if string contains only letters and white space
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeNumeric
			</td>
			<td>
				Checks if string contains only numbers
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeAlphanumeric
			</td>
			<td>
				Checks if string contains letters and numbers. In this method the string must have at least one letter and one number to be valid.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MayBeAlphanumeric
			</td>
			<td>
				Checks if string contains letters or numbers.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustContainSpecialCharacters
			</td>
			<td>
				Checks if string has any special character into it.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeEmail
			</td>
			<td>
				Checks if string is a valid email.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				IsWellFormatted
			</td>
			<td>
				Checks if string is well-formatted.
			</td>
			<td>
				<i>string pattern</i>: A Regular Expression that the string needs to match.
			</td>
		</tr>
		<tr>
			<td>
				MustBeGuid
			</td>
			<td>
				Checks if string is a Guid
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				HasAtLeastWords
			</td>
			<td>
				Checks if string has at least X words
			</td>
			<td>
				<i>int X</i>: The minimum words the specified string must has
			</td>
		</tr>
		<tr>
			<td>
				MustBeSafe*
			</td>
			<td>
				Checks if value matchs the safety criteria
			</td>
			<td>
				None
			</td>
		</tr>
	</tbody>
</table>
<br/>
<p>* Criteria of this method includes the following word/characters:</p>
<ul>
	<li><</li>
	<li>></li>
	<li>script</li>
	<li>alert</li>
	<li>insert</li>
	<li>update</li>
	<li>select</li>
	<li>delete</li>
	<li>drop</li>
	<li>where</li>
	<li>--</li>
	<li>/*</li>
</ul>