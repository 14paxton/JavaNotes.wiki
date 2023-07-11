# Algos
## binary search

```java
public class BinarySearch {

    public static int find(int[] numbers, int target) {
        int min = 0, max = numbers.length-1;

        while (min <= max) {
            int pos = (min+max) / 2;
            if (numbers[pos] == target) {
                return pos;
            }
            if (numbers[pos] < target) {
                min = pos + 1;
            } else {
                max = pos - 1;
            }
        }

        // +1, because 0 belongs to positive indices
        return -(min+1);
    }
}
```
## Selection Sort

<h1 id="selection-sort-implementation" style="box-sizing: border-box; margin-top: 3rem; margin-bottom: 1.5rem; font-weight: 400; line-height: 1.2; font-size: 1.9rem; color: var(--heading-color); font-family: Lato, &quot;Microsoft Yahei&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Selection Sort implementation</h1><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; color: rgb(52, 52, 60); font-family: &quot;Source Sans Pro&quot;, &quot;Microsoft Yahei&quot;, sans-serif; font-size: 16.48px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The central part of the algorithm is just the execution of the above 3 steps:</p><div class="language-java highlighter-rouge" style="box-sizing: border-box; border-radius: 6px; background: var(--highlight-bg-color); color: var(--highlighter-rouge-color); margin-top: 0.5rem; margin-bottom: 1.2em; font-family: &quot;Source Sans Pro&quot;, &quot;Microsoft Yahei&quot;, sans-serif; font-size: 16.48px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="code-header" style="box-sizing: border-box; user-select: none; display: flex; justify-content: space-between; align-items: center; height: 2.25rem;"><span data-label-text="Java" style="box-sizing: border-box;"><i class="fas fa-code small" style="box-sizing: border-box; font-size: 11.536px; font-weight: 900; -webkit-font-smoothing: antialiased; display: inline-block; font-style: normal; font-variant: normal; text-rendering: auto; line-height: 1; font-family: &quot;Font Awesome 5 Free&quot;; user-select: none; margin-right: 0.4rem; color: var(--code-header-icon-color);"></i></span><button aria-label="copy" data-title-succeed="Copied!" data-original-title="" title="" style="box-sizing: border-box; border-radius: 6px; margin: 0px; font-family: inherit; font-size: inherit; line-height: inherit; overflow: visible; text-transform: none; appearance: button; cursor: pointer; border: 1px solid rgba(0, 0, 0, 0); height: 2.25rem; width: 2.25rem; padding: 0px; background-color: inherit;"><i class="far fa-clipboard" style="box-sizing: border-box; -webkit-font-smoothing: antialiased; display: inline-block; font-style: normal; font-variant: normal; text-rendering: auto; line-height: 1; font-weight: 400; font-family: &quot;Font Awesome 5 Free&quot;; user-select: none; color: var(--code-header-icon-color);"></i></button></div><div class="highlight" style="box-sizing: border-box; border-radius: 6px; background: var(--highlight-bg-color); overflow: auto; padding-top: 0.5rem; padding-bottom: 1rem;"><code style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 14.42px; color: rgba(0, 0, 0, 0); overflow-wrap: break-word; hyphens: none;">

1 2 3 4 5 6 7 8 9 10 11 | public void sort(int[] values) {     // 1. Iteration over the input data     for (int i = 0; i < values.length; i++) {          // 2. Find the index of the smallest element         int minPos = indexOfMinimum(values, i);                  // 3. Move the smallest element into the current position         swap(values, i, minPos);     } }
-- | --


</code></div></div>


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