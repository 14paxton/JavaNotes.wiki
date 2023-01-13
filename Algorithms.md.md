# Algos

## filter string
```java
public static Boolean QuestionsMarks(String str) {
        AtomicBoolean returnVal = new AtomicBoolean(Boolean.FALSE);
        LinkedHashMap<Integer, Character> indexForNumberMap = new LinkedHashMap<>();
        AtomicInteger index = new AtomicInteger(0);

        List<Character> theList = str.chars()
                .filter(w -> {
                    boolean isDigit = (w >= 47 && w <= 57);
                    boolean isQuestionMark = w == 63;

                    if (isDigit || isQuestionMark) {
                        if (isDigit) {
                            indexForNumberMap.put(index.get(), (char) w);
                        }

                        index.getAndIncrement();
                        return true;
                    }

                    return false;
                })
                .mapToObj(o -> (char) o)
                .toList();

        if (theList.stream().anyMatch(Character::isDigit)) {
            Set<Integer> keys = indexForNumberMap.keySet();
            Integer[] arr = keys.toArray(new Integer[0]);
            boolean enoughQuestionMarks = true;

                for (int i = 0; i < arr.length - 1; i++) {
                    int firstIndex = indexForNumberMap.get(arr[i]);
                    int nextIndex = indexForNumberMap.get(arr[i + 1]);

                    if (enoughQuestionMarks && Character.getNumericValue( firstIndex) + Character.getNumericValue(nextIndex )== 10) {
                        enoughQuestionMarks = arr[i + 1] - arr[i] == 4;
                        returnVal.set(enoughQuestionMarks);
                    }
                }
        }

        return returnVal.get();
    }
```