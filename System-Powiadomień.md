## Dodanie nowego typu powiadomienia

### 1. Definicja detali powiadomienia

W pliku `Models/NotificationDetails.cs` dodajemy model detali dla nowego typu powiadomienia.

Na przykład:

```cs
public class NotificationNewRestaurantReview : NotificationDetails
{
    public required int RestaurantId { get; init; }
    public required string RestaurantName { get; init; }
    public required string? RestaurantLogo { get; init; }
    public required int ReviewId { get; init; }
    public required int Stars { get; init; }
    public required string? Contents { get; init; }
    public required string AuthorId { get; init; }
    public required string AuthorName { get; init; }
    public required string? AuthorPhoto { get; init; }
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
            RestaurantLogo = uploadService.GetPathForFileName(review.Restaurant.LogoFileName),
            ReviewId = review.Id,
            Stars = review.Stars,
            Contents = review.Contents,
            AuthorId = review.AuthorId,
            AuthorName = review.Author.FullName,
            AuthorPhoto = uploadService.GetPathForFileName(review.Author.PhotoFileName),
        });
}
```

### 3. Wywołujemy metodę fabryczną w odpowiednim miejscu

```cs
public async Task<Result<ReviewVM>> CreateReviewAsync(...)
{
    ...
    await context.SaveChangesAsync();
    await notificationService.NotifyNewRestaurantReview(restaurant.Group.OwnerId, newReview.Id);
    ...
}