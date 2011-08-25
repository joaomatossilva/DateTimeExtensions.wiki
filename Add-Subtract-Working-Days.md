The simplest way I can show you how to use this extensions is by showing you this test:  
    
    [Test]  
    public void simple_calculation() {
        var friday = new DateTime(2011,5,13); // A friday  
        var friday_plus_two_working_days = friday.AddWorkingDays(2); // friday + 2 working days  
			
        Assert.IsTrue(friday_plus_two_working_days == friday.AddDays(4));  
        Assert.IsTrue(friday_plus_two_working_days.DayOfWeek == DayOfWeek.Tuesday);  
    }
Behind the hood, by calling AddWorkingDays without specifying a WorkingDayCultureInfo will try to locate a WorkingDayCultureInfo for the current CultureInfo in the current thread. This may lead to unexpected results if you are **not aware** witch CultureInfo you're running.

You can allways explicitly define explicitly the WorkingDayCultureInfo you wish to make your calculations like this:  
    
    [Test]
    public void recomended_calculation() {
        var workingDayCultureInfo = new WorkingDayCultureInfo("pt-PT");
        var friday = new DateTime(2011, 5, 13); // A friday
        var friday_plus_two_working_days = friday.AddWorkingDays(2, workingDayCultureInfo); // friday + 2 working days

        Assert.IsTrue(friday_plus_two_working_days == friday.AddDays(4));
        Assert.IsTrue(friday_plus_two_working_days.DayOfWeek == DayOfWeek.Tuesday);
    }
Or you can ensure you're running the desired Thread CultureInfo:
    
    [Test]
    public void globally_recomended_calculation() {
        //Ensure we're running on portuguese context
        Thread.CurrentThread.CurrentCulture = new CultureInfo("pt-PT");

        var friday = new DateTime(2011, 5, 13); // A friday
        var friday_plus_two_working_days = friday.AddWorkingDays(2); // friday + 2 working days

        Assert.IsTrue(friday_plus_two_working_days == friday.AddDays(4));
        Assert.IsTrue(friday_plus_two_working_days.DayOfWeek == DayOfWeek.Tuesday);
    }