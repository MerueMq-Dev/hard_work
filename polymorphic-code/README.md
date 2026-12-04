# Полиморфный код в MusicSync

В материале «Пишем правильный полиморфный код» мне понравился пример со списком дел. Если код просто перебирает задачи, зачем ему знать, как устроена каждая из них? Я попробовал задать тот же вопрос к коду MusicSync. Например, при сборке страницы я беру первые двадцать записей и проверяю, есть ли двадцать первая. Для этого мне вообще не нужно знать, что лежит в этих записях.

## 1. Расстояние Левенштейна

**Было.** Я использовал `FuzzyTrackMatcher.LevenshteinDistance` для сравнения текста, поэтому метод принимал две строки.

```csharp
private static int LevenshteinDistance(string left, string right)
// Внутри цикла:
var cost = left[i - 1] == right[j - 1] ? 0 : 1;
```

**Стало.** Метод принимает два диапазона элементов одного типа, которые можно сравнивать на равенство.

```csharp
internal static int LevenshteinDistance<T>(ReadOnlySpan<T> left, ReadOnlySpan<T> right)
    where T : IEquatable<T>
// Перед циклом:
var equality = EqualityComparer<T>.Default;
// Внутри цикла:
var cost = equality.Equals(left[i - 1], right[j - 1]) ? 0 : 1;
```

Если посмотреть на сам цикл, ему всё равно, что именно стоит на очередной позиции. Он проверяет, одинаковые ли два элемента, и решает, считать ли замену. Строки я по-прежнему передаю через `AsSpan()`, а в тесте тот же метод сравнивает последовательности `Guid`. Оценку сходства из расстояния, как и раньше, получает `Similarity`.

## 2. Сверка начала целевого плейлиста

**Было.** Перед продолжением переноса `ProcessTransferJob.VerifyPrefix` сравнивал треки в целевом плейлисте с началом запланированного списка. Оба списка были строковыми.

```csharp
private static void VerifyPrefix(IReadOnlyList<string> expected, IReadOnlyList<string> actual)
{
    if (actual.Count > expected.Count || actual.Where((id, position) => id != expected[position]).Any())
        throw new PlaylistDeliveryConflictException();
}
```

**Стало.** Тип идентификатора передаётся как параметр `T`.

```csharp
internal static void VerifyPrefix<T>(IReadOnlyList<T> expected, IReadOnlyList<T> actual)
{
    if (actual.Count > expected.Count)
        throw new PlaylistDeliveryConflictException();

    var equality = EqualityComparer<T>.Default;
    for (var position = 0; position < actual.Count; position++)
    {
        if (!equality.Equals(actual[position], expected[position]))
            throw new PlaylistDeliveryConflictException();
    }
}
```

Здесь важно сравнить каждую позицию. Если я собирался перенести `[2, 2, 3]`, а в плейлисте уже лежит `[2, 3]`, продолжать нельзя — потерялось второе вхождение трека `2`. Это правило одинаково работает и для чисел, и для строковых ID. При сравнении строк регистр по-прежнему учитывается.

## 3. Сборка страницы из результатов запроса

**Было.** Запрос истории брал одну запись про запас. По ней он определял `HasMore`, а на страницу отдавал только нужное количество.

```csharp
return new TransferHistoryPage(rows.Take(PageSize).ToArray(), page, rows.Length > PageSize);
```

Запросы запусков переноса и библиотеки повторяли этот приём на других данных.

**Стало.** Я вынес обрезку списка и проверку лишней записи в `FromLookahead<T>`.

```csharp
public static (T[] Items, bool HasMore) FromLookahead<T>(IReadOnlyList<T> rows, int pageSize) =>
    (rows.Take(pageSize).ToArray(), rows.Count > pageSize);
```

В историю я передаю записи переносов, в список запусков — представления запусков, а в библиотеку — строковые ключи. Для `FromLookahead<T>` всё это просто элементы в заданном порядке. Данные для ответа по-прежнему готовит каждый запрос.

## 4. Построение плана доставки

**Было.** `TransferDeliveryPlan.Build` требовал `IReadOnlyList`, как будто ему нужен доступ к исходным совпадениям по индексу.

```csharp
public static IReadOnlyList<DeliveryTrack> Build(IReadOnlyList<AcceptedTrackPosition> matches,
    Func<string, string> canonicalId, TransferRunDuplicatePlan? duplicatePlan)
```

**Стало.** Метод принимает `IEnumerable`, поэтому ему можно передать и список, и результат `yield return`.

```csharp
public static IReadOnlyList<DeliveryTrack> Build(IEnumerable<AcceptedTrackPosition> matches,
    Func<string, string> canonicalId, TransferRunDuplicatePlan? duplicatePlan)
```

На первом шаге я один раз перебираю совпадения, привожу ID к единому виду и получаю массив для дальнейшей работы. Исходная коллекция нужна только для этого прохода. Порядок берётся из входной последовательности. Если несколько дублей объединяются в одну запись доставки, в ней остаются все позиции исходных треков.

## 5. Выбор алгоритма матчинга

**Было.** `TrackResolver` получал конкретный `FuzzyTrackMatcher` через конструктор и использовал его и для подбора трека, и для оценки отдельных кандидатов.

```csharp
// Параметр конструктора:
FuzzyTrackMatcher fuzzyMatcher
// В ResolveAsync:
var result = await fuzzyMatcher.MatchAsync(source, candidates, cancellationToken);
```

**Стало.** Я передаю в `TrackResolver` интерфейс `IScoredTrackMatcher`. В нём есть подбор кандидата и оценка одной пары треков.

```csharp
public interface IScoredTrackMatcher : ITrackMatcher
{
    double Score(TrackIdentity source, TrackIdentity candidate);
}
```

```csharp
// Параметр конструктора:
IScoredTrackMatcher matcher
// В ResolveAsync:
var result = await matcher.MatchAsync(source, candidates, cancellationToken);
```

Сценарий поиска по оценкам решает, стоит ли делать ещё один запрос и каких кандидатов показать модели. Ему нужна единая шкала уверенности, а как именно получилась оценка, решает матчер. Сейчас приложение использует прежний `FuzzyTrackMatcher`. Другую реализацию можно подключить через тот же интерфейс.

## Общий вывод

После этих правок я стал смотреть на сигнатуру как на подсказку о том, что метод вправе делать. Если методу нужно только сравнивать элементы, ему достаточно операции равенства. Если важны исходные позиции треков, их стоит оставить в типе. В плане доставки я поэтому сохранил `AcceptedTrackPosition` и ослабил только требование к коллекции.
