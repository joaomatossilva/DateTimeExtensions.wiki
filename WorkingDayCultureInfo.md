The `WorkingDayCultureInfo` is the core class on which is based the definition of any given date it's a working day or not.
It relies on two methods:
    
    public bool IsWorkingDay(DayOfWeek dayOfWeek)
    public bool IsWorkingDay(DateTime date)
The first one is the one responsible to define the working days of the week, as the second one extends it and uses the holidays exceptions.

Since we can have multiple WorkingDayCultureInfo's, there is also a property called Name.

The execution of those methods are relayed to specific strategies, the `IWorkingDayOfWeekStrategy` and the `IHolidayStrategy`. This is by design so we can improve the extensibility of this package as custom needs.

As a secondary functionality, this class can locate, from conventions, strategies implementations for both the interfaces above. By default, the strategies are located from the current CultureInfo. As an example, if we're runnig as "PT-pt" CultureInfo, this class will try to locate the `PT_PTHolidayStrategy`and `PT_PTWorkingDayOfWeekStrategy`. If not found, they'll fallback to `DefaultHolidayStrategy` and `DefaultWorkingDayOfWeekStrategy`.