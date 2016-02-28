## Описание

Опуская установку зависимостей и подключение всего этого, пример фильтрации событий:

```python
class EventFilter(filters.FilterSet):
    max_price = django_filters.NumberFilter(name="price", lookup_type='lte')
    min_price = django_filters.NumberFilter(name="price", lookup_type='gte')
    author = django_filters.CharFilter(name='author__user__username')
    class Meta:
        model = Event
        fields = ['price', 'name', 'min_price', 'max_price', 'author']


class EventListView(generics.ListCreateAPIView):
    """ Show Event with participants list.  """
    model = Event
    serializer_class = EventFullSerializer
    queryset = Event.objects.all()

    filter_backends = (filters.DjangoFilterBackend,)
    filter_class = EventFilter
```

В итоге, интуитивно понятно работают следующие запросы:
```
/api/events/?max_price=2000
/api/events/?min_price=400
/api/events/?author=intey
```
Создавать класс фильтра не обязательно, я его сделал, что бы можно было заюзать во вьюхах `list` и `detail`. 
Есть фильтр прям вот только для одной уникальной вьюхи, но надо так же переименовать `author__user__username` можно сделать и просто:

```python
class EventListView(generics.ListCreateAPIView):
    """ Show Event with participants list.  """
    model = Event
    serializer_class = EventFullSerializer
    queryset = Event.objects.all()

    filter_backends = (filters.DjangoFilterBackend,)
    max_price = django_filters.NumberFilter(name="price", lookup_type='lte')
    min_price = django_filters.NumberFilter(name="price", lookup_type='gte')
    author = django_filters.CharFilter(name='author__user__username')
    filter_fields = ['max_price', 'min_price', 'author']
```

## Links
[DRF + Django-filters](http://www.django-rest-framework.org/api-guide/filtering/#djangofilterbackend)

[django_filters](https://django-filter.readthedocs.org/en/latest/index.html)