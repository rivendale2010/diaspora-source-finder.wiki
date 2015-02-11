<?php
$startUrl = $_GET["startUrl"];
 
if (!strpos( "$startUrl","/posts/") || strpos("$startUrl","startUrl"))  {
        echo 'Diaspora Source Finder must be activated from the post view. <p>Please go back and try again while viewing a single post.<p>';
} else {
       
if (!$post_xml_file_content = file_get_contents( $startUrl . '.xml')) echo "";
$post_xml = simplexml_load_string($post_xml_file_content);
 
$handle = $post_xml->post->status_message->diaspora_handle;
if ($handle == '') $handle = ($post_xml->post->reshare->root_diaspora_id);
$handle_array = split('@',$handle);
 
if (!$post_json_file_content = file_get_contents( $startUrl . '.json')) echo "";
$post_json=json_decode($post_json_file_content,true);
 
if (!$stats_json_file_content = file_get_contents( 'https://' . $handle_array[1] . '/statistics.json')) echo "The post may contain private content or the author's pod may be unreachable.<p>";
$stats_json = json_decode($stats_json_file_content,true);
 
$guid = $post_xml->post->status_message->guid;
if ($guid == '') $guid = ($post_xml->post->reshare->root_guid);
$network = $stats_json["network"]; if ($network == '') $network = 'diaspora';
 
echo '<i>Instance</i> : ' . $startUrl; echo '<p>';
echo '<i>Author</i> : ' . $handle . '<p>';
echo '<i>Post GUID </i>: ' . $guid . '<p><p>';
echo '<i>Host </i> : ' . ($stats_json_file_content);
echo '<p><i>Message/Reshare </i> :' . ($post_xml_file_content);
echo '<p>';echo '<p><i>Suggested Source</i>: <b>' . $network . '</b><p>' ;
echo 'Diaspora * | <a href=https://' . $handle_array[1] . '/posts/' . $guid . '>Post</a> | ' ;
echo '<a href=https://' . $handle_array[1] . '/u/' . $handle_array[0] . '>Profile</a><p>';
echo 'RedMatrix | <a href=https://' . $handle_array[1] . '/channel/' . $handle_array[0] . '?f=&mid=' . $guid . '>Post</a> | ' ;
echo '<a href=https://' . $handle_array[1] . '/channel/' . $handle_array[0] . ' | >Profile </a><p>' ;
echo 'Friendica . | <a href=https://' . $handle_array[1] . '/display/' . $guid . '>Post</a> | ' ;
echo '<a href=https://' . $handle_array[1] . '/profile/' . $handle_array[0] . '>Profile</a>' ;
} //end if
?>

Submit a correction or amendment below (click here to make a fresh posting)
After submitting an amendment, you'll be able to view the differences between the old and new posts easily.

Syntax highlighting:

To highlight particular lines, prefix each line with ~~
