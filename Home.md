Welcome to the **ValidateMe** wiki!

**ValidateMe** is a domain validation lib. You can use it just to validate some variables or model's properties or you can even receive some user friendly error messages as well.

It was built as an extension lib to types like int, short, long, DateTime, string, TimeSpan, double and float.

It is simple to use.
You ask ValidateMe to ensure that your property or variable is something you want it to be.

You can put it inside your setter. For example, if you want you domain's string property to has some value and be greater than 10 characters length, you will do it like below:


    Validator.SetValidations((_) =>
    {
        value.MustHasValue(_);
        value.MustBeGreaterThan(10, _);
    });

    if (this.CheckValidations())
      _name = value;


Inside _Validator.SetValidations()_ all validations will be set. Then, when you need to check if the value matches all the requisites to be valid, all you need to do is call _this.CheckValidations()_.
Using ValidateMe like this will generate a single error message for each validation that fails. Then all you need to do to retrieve those messages is call _Notification.Get()_ .

This method will return a _IReadOnlyList<string>_. Each string on the list will be like $"{_code}: {_message}".

Besides domain validation. You can simply use ValidateMe to check some variables values. As said before, ValidateMe is just an extension library. All methods returns bool values telling whether the validation has failed or not. So, if you want to check if some variable pass some kind of validation, you can use it in a simple if or ternary just as follows:


`string email = "mustbe@email.com";

if (email.MustBeEmail(false)) {

  //do something with valid email...

} else {

   //do something with invalid email...

}

`

As you can notice, we passed false as parameter to validation method. **This parameter is set default to true** and it is the value that tells ValidateMe methods to create an error notification. So, if you are not interested in create such message, all you need to do is pass false as the first parameter.

Just to finish, you can add ValidateMe on your application by downloading it from nuget.org.

Please feel free to send messages to make the library better.
Any help will be appreciated.

You can find me @ rodrigo.silva43@fatec.sp.gov.br

Sorry for any english mistakes.

