# Brave Field -> Radio
Uses native radio. You can build by passing options in following 3 Ways. 

1. Array of strings
2. Value / Label object
3. Array of objects

# Example using Array of Strings. 

```
   <BraveField
        type="radio"
        :options="[
          { label: 'France', value: 'fr', attrs: { disabled: true } },
          { label: 'Germany', value: 'de', attrs: { disabled: true } },
          { label: 'Spain', value: 'es', attrs: { disabled: true } },
          { label: 'Italy', value: 'ie' },
          { label: 'Greece', value: 'gr', attrs: { disabled: true } },
        ]"
        v-model="selectValue3"
        class="h-4 w-4 border-gray-300 bg-gray-100 
        text-blue-600 focus:ring-2 focus:ring-blue-500 dark:border-gray-600 
        dark:bg-gray-700 dark:ring-offset-gray-800 dark:focus:ring-blue-600"
      />

```

## BraveField Component

### Props

- `type`: The type of input, which in this case is set to "radio".
- `options`: An array of strings representing the different options that can be selected by the user.
- `v-model`: The value of the currently selected option. This is a required prop that must be bound to a data variable in the parent component.
- `class`: A string of CSS classes to be applied to the radio input element.

### CSS Classes

- `h-4`: Sets the height of the radio input to 4 pixels.
- `w-4`: Sets the width of the radio input to 4 pixels.
- `border-gray-300`: Sets the border color to a light shade of gray.
- `bg-gray-100`: Sets the background color to a very light shade of gray.
- `text-blue-600`: Sets the text color to a shade of blue.
- `focus:ring-2`: Sets the focus outline to be a thin ring around the radio input element.
- `focus:ring-blue-500`: Sets the color of the focus ring to a shade of blue.
- `dark:border-gray-600`: Sets the border color to a darker shade of gray when the page is in "dark mode".
- `dark:bg-gray-700`: Sets the background color to a darker shade of gray when the page is in "dark mode".
- `dark:ring-offset-gray-800`: Sets the color of the focus ring offset to a very dark shade of gray when the page is in "dark mode".
- `dark:focus:ring-blue-600`: Sets the color of the focus ring to a shade of blue when the page is in "dark mode".



