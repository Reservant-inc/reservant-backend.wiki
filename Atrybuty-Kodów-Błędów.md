## Atrybuty

### ErrorCode
```cs
[ErrorCode(propertyName, errorCode)]
[ErrorCode(propertyName, errorCode, description)]
```
Używamy, kiedy mamy ifa w metodzie, który zwraca `new ValidationFailure`.

Oznacza, że metoda może zwrócić wskazany kod błędu.

### MethodErrorCodes
```cs
[MethodErrorCodes<ServiceClass>(nameof(ServiceClass.Method))]
[MethodErrorCodes(typeof(ServiceClass), nameof(ServiceClass.Method))]
```
Używamy, kiedy metoda wywołuje inną metodę i zwraca zwrócone przez nią błędy.

Oznacza, że metoda może zwrócić wszystkie kody błędów, zwracane przez wskazaną
metodę.

Podanie klasy przez `typeof(...)` jest wymagane np. dla metody `PaginateAsync`,
dlatego że klasa `Utils` jest statyczna.

### ValidatorErrorCodes
```cs
[ValidatorErrorCodes<ValidatedType>]
```
Używamy, kiedy metoda waliduje obiekt o podanym typie za pomocą `ValidateAsync`.

Oznacza, że metoda może zwrócić wszystkie kody błędów, zwracane przez walidator
podanego typu.

## Przykład
```cs
class TestController(TestService test) : StrictController
{
    [MethodErrorCodes<TestService>(nameof(TestService.TestMethod))]
    async Task<ActionResult> TestEndpoint(...)
    {
        return OkOrErrors(await service.TestMethod(...));
    }
}

class TestService
{
    [ErrorCode(null, ErrorCodes.AccessDenied)]
    [ValidatorErrorCodes<TestObject>]
    async Task<Result> TestMethod(TestObject obj)
    {
        if (...)
        {
            return new ValidationFailure
            {
                PropertyName = null,
                ErrorCode = ErrorCodes.AccessDenied,
            }
        }

        var result = await validationService.ValidateAsync(obj);
        if (result.IsErrors)
        {
            return result.Errors;
        }
    }
}
```