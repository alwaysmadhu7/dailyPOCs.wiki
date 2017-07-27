package com.metasks;

import java.text.NumberFormat;
import java.util.Locale;

public class NumberReadable {
public static void main(String[] args) {
	String myString = NumberFormat.getInstance().format(12345698789L);
	System.out.println(myString);
	
	NumberFormat format=NumberFormat.getInstance(Locale.FRENCH);
	String frenchNumber=format.format(12345698789L);
	System.out.println(frenchNumber);
	
	String redableString=customFunction("12");
	System.out.println(redableString);
	String redableString2=customFunction("125");
	System.out.println(redableString2);
	String redableString3=customFunction("1269");
	System.out.println(redableString3);
	String redableString4=customFunction("12456");
	System.out.println(redableString4);
	String redableString5=customFunction("1289569");
	System.out.println(redableString5);
	String redableString6=customFunction("124568972");
	System.out.println(redableString6);
}

private static String customFunction(String string) {
	String formatted="";
	if(string.length()>1){
		formatted=string.substring(0, 1);
		string=string.substring(1);
	}
	while(string.length()>3){
		formatted+=","+string.substring(0, 2);
		string=string.substring(2);
	}
	return formatted+","+string+".00";
}
}



12,345,698,789
12 345 698 789
1,2.00
1,25.00
1,269.00
1,24,56.00
1,28,95,69.00

------------------------------------------------------------------------------


















package com.me.pack;

import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.Month;
import java.time.MonthDay;
import java.time.OffsetDateTime;
import java.time.Period;
import java.time.YearMonth;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class Java8Date {
	public static void main(String[] args) {
		// java.time.* all are thread safe and immutable
		// import java.time.

		LocalDate localDate = null, todaydate;

		localDate = LocalDate.now();
		System.out.println(localDate + "---" + localDate.getYear() + "---" + localDate.getMonth() + "--"
				+ localDate.getDayOfMonth());

		todaydate = LocalDate.of(2017, 7, 26);
		System.out.println(todaydate);

		if (localDate.equals(todaydate)) {
			System.out.println("equal");
		}

		MonthDay monthDay = MonthDay.of(todaydate.getMonth(), todaydate.getDayOfMonth());
		MonthDay currentMonthDay = MonthDay.from(todaydate);
		if (monthDay.equals(currentMonthDay)) {
			System.out.println("equal");
		}

		LocalTime localTime = LocalTime.now();
		System.out.println(localTime);

		localDate = localDate.plusDays(5);
		System.out.println(localDate);

		LocalDate localDateNow = LocalDate.now();
		LocalDate localDateYesterday = LocalDate.of(2017, 7, 27);
		if (localDateYesterday.isAfter(localDateNow)) {
			System.out.println("It's tomorrow");
		}
		LocalDate localDateTomorrow = localDateNow.minusDays(1);
		if (localDateNow.isBefore(localDateYesterday)) {
			System.out.println("It's yesterday");
		}

		ZoneId zoneId = ZoneId.of("America/New_York");
		LocalDateTime localDateTime = LocalDateTime.now();
		ZonedDateTime zonedDateTime = ZonedDateTime.of(localDateTime, zoneId);
		System.out.println(zonedDateTime);

		YearMonth yearMonth = YearMonth.now();
		YearMonth expirationYearMonth = YearMonth.of(2090, 3);
		System.out.println(expirationYearMonth);

		if (localDateNow.isLeapYear()) {
			System.out.println("Leap Year");
		} else {
			System.out.println("Not Leap year");
		}

		Period period = Period.between(localDateTomorrow, localDateNow);
		System.out.println(period.getDays());

		Instant currentStamp = Instant.now();
		System.out.println(currentStamp);

		LocalDateTime datetime = LocalDateTime.of(2014, Month.JANUARY, 14, 19, 30);
		ZoneOffset offset = ZoneOffset.of("+05:30");
		OffsetDateTime date = OffsetDateTime.of(datetime, offset);
		System.out.println("Date and Time with timezone offset in Java : " + date);

		// String stringDate = "20140912";
		// LocalDate dateFormat = LocalDate.parse(stringDate,
		// DateTimeFormatter.ISO_OFFSET_DATE);
		// System.out.println("++", tringDate, dateFormat);

		String goodFriday = "Apr 18 2014";
		try {
			DateTimeFormatter formatter = DateTimeFormatter.ofPattern("MMM dd yyyy");
			LocalDate holiday = LocalDate.parse(goodFriday, formatter);
			System.out.printf("Successfully parsed String %s, date is %s%n", goodFriday, holiday);
		} catch (DateTimeParseException ex) {
			System.out.printf("%s is not parsable!%n", goodFriday);
			ex.printStackTrace();
		}

	}
}






package com.me.pack;

import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.time.LocalDate;
import java.util.Calendar;
import java.util.Date;


public class SwapWithout3 {
	static int slen=0;
@SuppressWarnings("deprecation")
public static void main(String[] args) throws ParseException {
	swap(120,350);
	dateConversion();
	int slen=length("eye hyderabad");
	System.out.println(slen);
}

private static void dateConversion() throws ParseException {
	SimpleDateFormat simpleDateFormat=new SimpleDateFormat("DD-MM-YYYY");
	String string="12-9-2015";
	Date date=simpleDateFormat.parse(string);
	Calendar  calendar=Calendar.getInstance();
	calendar.setTime(date);
	System.out.println(calendar.getTime());
	Date date2=Calendar.getInstance().getTime();
	System.out.println(date2);
}

private static int length(String str) {
    if (str.equals(""))
        return 0;
    else
        return length(str.substring(1)) + 1;
}

private static void swap(int s, int d) {
	System.out.println("Before:   "+s+"---"+d);
	s=s+d;
	d=s-d;
	s=s-d;
	System.out.println("After   "+s+"---"+d);
}
}
