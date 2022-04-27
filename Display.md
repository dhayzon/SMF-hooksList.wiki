Display.php
 ```php
      call_integration_hook('integrate_display_buttons', array(&$context['normal_buttons']));

      call_integration_hook('integrate_mod_buttons', array(&$context['mod_buttons']));

      call_integration_hook('integrate_prepare_display_context', array(&$output, &$message, $counter));

      call_integration_hook('integrate_query_message', array(&$msg_selects, &$msg_tables, &$msg_parameters));
 
      call_integration_hook('integrate_display_message_list', array(&$messages, &$posters));

      call_integration_hook('integrate_poll_buttons');
 
      call_integration_hook('integrate_display_topic', array(&$topic_selects, &$topic_tables, &$topic_parameters));
 ```