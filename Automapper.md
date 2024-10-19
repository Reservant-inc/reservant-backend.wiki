## Konwertacja modeli na DTO
Musimy wstrzyknąć `IMapper mapper` do serwisu.

### Zwykłe mapowanie
```cs
return mapper.Map<RestaurantVM>(restaurant);
```

### Mapowanie w zapytaniach LINQ
```cs
return await context.Restaurants
    .ProjectTo<RestaurantVM>(mapper.ConfigurationProfile) // Konwertujemy każdą restaurację
    .ToListAsync();
```

## Konfiguracja mappera
W podfolderach DTO (czyli np. `Dtos/Employments`), są umieszczone klasy o nazwie `Mappings`, np. taka:
```cs
/// <summary>
/// Mapping profile for employment DTOs
/// </summary>
public class Mappings : Profile
{
    /// <inheritdoc />
    public Mappings()
    {
        CreateMap<Employment, EmploymentVM>(); // Definiujemy mapowanie z Employment na EmploymentVM
    }
}
```
Takie klasy definiują jak mamy tworzyć DTO na podstawie obiektów modeli. Jeden profil może zawierać wiele mapowań.

Nie musimy nic robić z propertiesami w dwóch przypadkach:
- nazwa w DTO jest taka sama jak i w modelu (np. `dto.RestaurantId = model.RestaurantId`)
- nazwa w DTO wygląda jak sklejona ścieżka w modelu (np. `dto.RestaurantName = model.Restaurant.Name`)

Dla reszty propertiesów, musimy wskazać mapperowi, co ma z nimi robić:
```cs
CreateMap<Restaurant, RestaurantSummaryVM>()
    .MapMemberFrom(dto => dto.IsVerified,
        restaurant => restaurant.VerifierId != null)
    .MapMemberFrom(dto => dto.Rating,
        restaurant => restaurant.Reviews.Average(review => (double?)review.Stars) ?? 0)
    .MapMemberFrom(dto => dto.Tags,
        restaurant => restaurant.Tags.Select(tag => tag.Name)); // Nie musimy dawać .ToList()
```

Dla propertiesów zawierających ścieżki do plików, jest oddzielna metoda:
```cs
CreateMap<Restaurant, RestaurantSummaryVM>()
    .MapUploadPath(dto => dto.Logo,
        restaurant => restaurant.LogoFileName, urlService) // UrlService normalnie dodajemy do parametrów
                                                           // konstruktora profilu
```