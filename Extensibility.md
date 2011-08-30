There are two main points for extensibility. The first one is to implement custom IHolidayStrategy or IWorkingDayOfWeekStrategy. The other one is to implement a full custom IWorkingDayCultureInfo.  
The end result should be the same for both.  
  
This is an example of a custom IHolidayStrategy that defines Today as an holiday.  
    
    public class CustomHolidayStrategy : IHolidayStrategy {
        public bool IsHoliDay(DateTime day) {
            if (day.Date == DateTime.Today)
                return true;
            return false;
        }

        public IEnumerable<Holiday> Holidays {
            get { return null;  }
        }
    }

    [Test]
    public void provide_custom_strategies() {
        var customWorkingDayCultureInfo = new WorkingDayCultureInfo() {
            LocateHolidayStrategy = (name) => new CustomHolidayStrategy() ,
        };

        Assert.IsTrue(DateTime.Today.IsWorkingDay(customWorkingDayCultureInfo) == false);
        Assert.IsTrue(DateTime.Today.AddDays(1).IsWorkingDay(customWorkingDayCultureInfo) == true);
    }

This is another example that defines a 3-day weekend (even if this specific case is not common in a real world application, there are cases of working turns rotations that the day off isn't on weekends):  

    public class CustomWorkingDayCultureInfo : IWorkingDayCultureInfo {
        public bool IsWorkingDay(DateTime date) {
            return true;
        }

        public bool IsWorkingDay(DayOfWeek dayOfWeek) {
            switch (dayOfWeek) {
                case DayOfWeek.Sunday:
                case DayOfWeek.Saturday:
                case DayOfWeek.Friday:
                return false;
            default:
                return true;
            }
        }
    
        public IEnumerable<Holiday> Holidays {
            get {
                return null;
            }
        }

        public string Name {
            get { return "Hello World!"; }
        }
    }

    [Test]
    public void provide_custom_culture() {
        var customWorkingDayCultureInfo = new CustomWorkingDayCultureInfo();
        var today = DateTime.Today;
        var next_friday = today.NextDayOfWeek(DayOfWeek.Friday);
    
        Assert.IsTrue(next_friday.IsWorkingDay(customWorkingDayCultureInfo) == false);
    }