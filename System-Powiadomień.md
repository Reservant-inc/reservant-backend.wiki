## Dodanie nowego typu powiadomienia

### 1. Definicja detali powiadomienia

W pliku `Models/NotificationDetails.cs` dodajemy model detali dla nowego typu powiadomienia.

**Co ma być w detalach?** Informacja do wyświetlenia na liście powiadomień. Na przykład, nazwy i ID
powiązanych obiektów (dla przeniesienia użytkownika do odpowiedniej strony po kliknięciu). Detale są
zapisywane w postaci JSON w bazie danych, więc trzeba uważać, żeby podawać tylko niezbędne dane.
Nie używamy tu klas ani nie podajemy tu zdjęć!

Na przykład:

```cs
public class NotificationNewRestaurantReview : NotificationDetails
{
    public required int RestaurantId { get; init; }
    public required string RestaurantName { get; init; }
    public required int ReviewId { get; init; }
    public required int Stars { get; init; }
    public required string? Contents { get; init; }
    public required string AuthorId { get; init; }
    public required string AuthorName { get; init; }
}
```

### 2. Metoda fabryczna dla typu powiadomienia

W klasie `NotificationService` dodajemy nową metodę fabryczną:

```cs
public async Task NotifyNewRestaurantReview(
    string targetUserId, int reviewId)
{
    var review = await context.Reviews
        .AsNoTracking()
        .Include(r => r.Restaurant)
        .Include(r => r.Author)
        .SingleAsync(r => r.Id == reviewId);
    await NotifyUser(
        targetUserId,
        new NotificationNewRestaurantReview
        {
            RestaurantId = review.Restaurant.Id,
            RestaurantName = review.Restaurant.Name,
            ReviewId = review.Id,
            Stars = review.Stars,
            Contents = review.Contents,
            AuthorId = review.AuthorId,
            AuthorName = review.Author.FullName,
        },
        photoFileName: review.Restaurant.LogoFileName);
}
```

Parametr `photoFileName`, to nazwa zdjęcia, które będzie wyświetlane z boku w UI.

### 3. Wywołujemy metodę fabryczną w odpowiednim miejscu

```cs
public async Task<Result<ReviewVM>> CreateReviewAsync(...)
{
    ...
    await context.SaveChangesAsync();
    await notificationService.NotifyNewRestaurantReview(restaurant.Group.OwnerId, newReview.Id);
    ...
}