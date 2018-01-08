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
				MustBePast
			</td>
			<td>
				Checks if the value.Date is in the past.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeFuture
			</td>
			<td>
				Checks if the value.Date is in the future.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeToday
			</td>
			<td>
				Checks if value is today.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeYesterday
			</td>
			<td>
				Checks if value is yesterday.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeTomorrow
			</td>
			<td>
				Checks if value is tomorrow.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeInLast365Days
			</td>
			<td>
				Checks if the value is in the last 365 days.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeInNext365Days
			</td>
			<td>
				Checks if the value is in the next 365 days.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeDawn
			</td>
			<td>
				Checks if value's hour is dawn. Dawn is considered between 0 AM and 6 AM
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeMorning
			</td>
			<td>
				Checks if value's hour is morning. Morning is considered between 6 AM and 12 PM
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeAfternoon
			</td>
			<td>
				Checks if value's hour is afternoon. Afternoon is considered between 12 PM and 6 PM (18h)
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeEvening
			</td>
			<td>
				Checks if value's hour is evening. Evening is considered between 6 PM (18h) and 12 AM (0h)
			</td>
			<td>
				None
			</td>
		</tr>
			<tr>
			<td>
				MustBeLeapYear
			</td>
			<td>
				Checks if value's year is Leap Year.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeMoreRecentThan
			</td>
			<td>
				Checks if value is more recent than X
			</td>
			<td>
				<i>DateTime X</i>: Value to be compared
			</td>
		</tr>
		<tr>
			<td>
				MustBeOlderThan
			</td>
			<td>
				Checks if value is older than X
			</td>
			<td>
				<i>DateTime X</i>: Value to be compared
			</td>
		</tr>
		<tr>
			<td>
				MustBeWeekday
			</td>
			<td>
				Checks if value's day is weekday. Weekday is considered between Monday and Friday.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustBeWeekend
			</td>
			<td>
				Checks if value's day is weekend. Weekend is considered Saturday and Sunday.
			</td>
			<td>
				None
			</td>
		</tr>
		<tr>
			<td>
				MustHasAtLeastYears
			</td>
			<td>
				Checks if value's year has at least X years from present year
			</td>
			<td>
				<i>int X</i>: Minimum quantity of years value must has 
			</td>
		</tr>
		<tr>
			<td>
				MustHasUpToYears
			</td>
			<td>
				Checks if value's year has up to X years from present year
			</td>
			<td>
				<i>int X</i>: Maximum quantity of years value must has 
			</td>
		</tr>
		<tr>
			<td>
				MustHasAtLeastDays
			</td>
			<td>
				Checks if value's day has at least X days from present day
			</td>
			<td>
				<i>int X</i>: Minimum quantity of days value must has 
			</td>
		</tr>
		<tr>
			<td>
				MustHasUpToDays
			</td>
			<td>
				Checks if value's day has up to X days from present day
			</td>
			<td>
				<i>int X</i>: Maximum quantity of days value must has 
			</td>
		</tr>
	</tbody>
</table>