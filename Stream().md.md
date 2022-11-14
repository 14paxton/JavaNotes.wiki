# Streams
## Map and Collect 
```Java
this.clientEntityMap.entrySet()
        .stream()
        .collect(Collectors.toMap(Map.Entry::getKey, entry-> entry
                .getValue()
                .stream()
                .map(e -> {
                    String externalCode = e.getDescription();
                    String externalCode = e.getDescription();
                    String externalCode = e.getDescription();
                    return Map.of("externalCode", "");
                })
                .collect(Collectors.toList())
        ));
```