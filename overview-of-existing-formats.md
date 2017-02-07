# standards

## iso 8601

  * https://en.wikipedia.org/wiki/ISO_8601

## rfc3339

  * https://tools.ietf.org/html/rfc3339

## utc

  * https://en.wikipedia.org/wiki/Coordinated_Universal_Time

## tai

  * https://en.wikipedia.org/wiki/International_Atomic_Time

# database systems

## postgresql

* https://www.postgresql.org/docs/9.6/static/datatype-datetime.html
* types
  * timestamp
    * microseconds precision (14 digits)
    * year range 4713 BCE - 294276 CE
    * storage size 8 bytes
    * optionally tz aware
  * timestamp with time zone
    * like timestamp
    * storage size 8 bytes (both with and without tzinfo which is weird)
      * https://stackoverflow.com/questions/28872761/time-zone-storage-in-postgresql-timestamps
  * date
    * storage 4 bytes
    * storage size 4 bytes
    * year range 4713 BCE - 5874897 CE
  * time without time zone
    * like timestamp
    * storage 8 bytes
  * time with time zone
    * storage 12 bytes

## mysql

* microsecond precision
  * https://dev.mysql.com/doc/refman/5.7/en/fractional-seconds.html
  * ‘MySQL 5.7 has fractional seconds support for TIME, DATETIME, and TIMESTAMP values, with up to microseconds (6 digits) precision’
* storage size
  * https://dev.mysql.com/doc/refman/5.7/en/storage-requirements.html
  * before mysql 5.6.4
    * YEAR 1 byte
    * DATE 3 bytes
    * TIME 3 bytes
    * DATETIME 8 bytes
    * TIMESTAMP 4 bytes
  * as of mysql 5.6.4
    * YEAR 1 byte
    * DATE 3 bytes
    * TIME 3 bytes + fractional seconds storage
    * DATETIME 5 bytes + fractional seconds storage
    * TIMESTAMP 4 bytes + fractional seconds storage
    * fractional seconds
      * precision 0: 0 bytes
      * precision 1, 2: 1 byte
      * precision 3, 4: 2 bytes
      * precision 5, 6: 3 bytes
* layout
  * https://dev.mysql.com/doc/internals/en/date-and-time-data-type-representation.html
  * TIME nonfractional part in 24 bits
    * 1 bit sign
    * 1 bit unused
    * 10 bits hour
    * 6 bits minute
    * 6 bits second
  * DATETIME nonfractional part in 40 bits
    * 1 bit sign
    * 17 bits year*13+month (year 0-9999, month 0-12)
    * 5 bits day
    * 5 bits hour
    * 6 bits minute
    * 6 bits second

## mssql

* datetime2 type
  * up to 100ns precision (7 decimal digits)
  * not tz aware
  * storage size
    * 6 bytes for precisions less than 3
    * 7 bytes for precisions 3 and 4
    * all other precisions require 8 bytes
  * https://msdn.microsoft.com/en-us/library/bb677335.aspx
* datetime type
  * precision rounded to increments of .000, .003, or .007 seconds
  * https://msdn.microsoft.com/en-us/library/ms187819.aspx
  * storage size 8 bytes
  * not tz aware

## sqlite

* millisecond precision
* https://www.sqlite.org/lang_datefunc.html


# programming languages

## c

* `time.h`

    ```
    struct timespec {
        time_t   tv_sec;        /* seconds */
        long     tv_nsec;       /* nanoseconds */
    };
    ```

    ```
    struct tm {
        int tm_sec;    /* Seconds (0-60) */
        int tm_min;    /* Minutes (0-59) */
        int tm_hour;   /* Hours (0-23) */
        int tm_mday;   /* Day of the month (1-31) */
        int tm_mon;    /* Month (0-11) */
        int tm_year;   /* Year - 1900 */
        int tm_wday;   /* Day of the week (0-6, Sunday = 0) */
        int tm_yday;   /* Day in the year (0-365, 1 Jan = 0) */
        int tm_isdst;  /* Daylight saving time */
    };
    ```

## java

* java 8
  * nanosecond precision
  * https://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html

## python

* https://docs.python.org/3/library/datetime.html
* the `datetime` classes have microsecond precision

## ruby

* nanosecond precision
* http://ruby-doc.org/core-2.0.0/Time.html
* 'Since Ruby 1.9.2, Time implementation uses a signed 63 bit integer, Bignum or Rational. The integer is a number of nanoseconds since the Epoch which can represent 1823-11-12 to 2116-02-20. When Bignum or Rational is used (before 1823, after 2116, under nanosecond), Time works slower as when integer is used.'


# protocols

## ntp

* https://en.wikipedia.org/wiki/Network_Time_Protocol
* precision
  * 32 bit seconds
  * 32 bit fractional seconds (233 picoseconds)
