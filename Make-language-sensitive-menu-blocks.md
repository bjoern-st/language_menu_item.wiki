After added this module you just need to preprocess you menu block by 

```
/**
 * implements templete_preprocess_block
 */
function TEMPLATE_preprocess_block(&$variables) {
  global $language;
  $langcode = $language->langcode;

  dpm($variables);
  dpm($variables['block']);

  if ($variables['theme_hook_original'] == 'THEME_YOUR_BLOCK_NAME') {

    foreach ($variables['content'] as $key => $value) {
      if (isset($value['#localized_options'])) {
        $options = $value['#localized_options'];

        if (isset($options['language']) && ($options['language']->langcode != $langcode)) {
          unset($variables['content'][$key]);
        }
      }
    }
  }
}
```