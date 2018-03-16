<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
<h1> Steps Module</h1>
<body bgcolor="#f0f0f8">
    <p>
        <br>This modules covers the detailed implementation of the functions being used to carry out the test cases.
            <br>  
            <br> This modules provides an High level API to selenium way of interacting with the browser.
            <br> The functions are general enough to accomodate an array of usage (
            <a href="#-click_on">click_on</a>("String")),
            <br> or sometimes designed for a specifc need, to cater a single purpose ( 
            <a href="#-gallery_next">gallery_next</a>() )
            <br>  
            <br> The purpose and usage of functions are defined.
        <br>
    </p>
    <p>
        <table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
            <tr bgcolor="#aa55cc">
                <td colspan=3 valign=bottom> 
                    <br>
                    <font color="#ffffff" face="helvetica, arial"><big><strong>Modules</strong></big></font>
                </td>
            </tr>
            <tr>
                <td bgcolor="#aa55cc">
                    <br><tt>      </tt><br>
                </td>
                <td> </td>
                <td width="100%">
                    <table width="100%" summary="list">
                        <tr>
                            <td width="25%" valign=top><a href="utils.config.html">utils.config</a>
                                <br>
                                <a href="unicodecsv.html">unicodecsv</a>
                                <br>
                            </td>
                            <td width="25%" valign=top><a href="os.html">os</a>
                                <br>
                                <a href="platform.html">platform</a>
                                <br>
                            </td>
                            <td width="25%" valign=top><a href="time.html">time</a>
                                <br>
                                <a href="selenium.webdriver.html">selenium.webdriver</a>
                                <br>
                            </td>
                            <td width="25%" valign=top></td>
                        </tr>
                    </table>
                </td>
            </tr>
        </table>
        <p>
            <table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
                <tr bgcolor="#eeaa77">
                        <br>
                        <font color="#ffffff" face="helvetica, arial"><big><strong>Functions</strong></big></font>
                </tr>
                <tr>
                    <td bgcolor="#eeaa77">
                        <br><tt>      </tt><br>
                    </td>
                    <td width="100%">
                        <dl>
                            <dt><a name="-add_broadcast_component"><strong>add_broadcast_component</strong></a>(component_name)</dt>
                            <dd>
                                <br><tt>add broadcast component of a particular type
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> component_name (string): the content type to add (e.g text, image, card, etc.)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-add_menu"><strong>add_menu</strong></a>()</dt>
                            <dd>
                                <br><tt>Adds a menu item (from persistent menu page)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-autopost_settings"><strong>autopost_settings</strong></a>()</dt>
                            <dd>
                                <br><tt>Clicks on the edit settings of the first autoposting channel</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-broadcast_upload"><strong>broadcast_upload</strong></a>(type, component_number
                                <font color="#909090">=None</font>)</dt>
                            <dd>
                                <br><tt>Uploads a file to particular broadcast component (in broadcast creation)
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> component_number (string): the component number (from top to bottom starting from 1)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-choose_select"><strong>choose_select</strong></a>(select_label, select_item
                                <font color="#909090">=None</font>)</dt>
                            <dd>
                                <br><tt>Clicks on the select element with a certain label and selects a certain option from the select dropdown
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> select_label (string): the label associated with the select element
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> select_item (string): the option inside the select dropdown (default will select first item)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-clear_field"><strong>clear_field</strong></a>()</dt>
                            <dd>
                                <br><tt>Clears the content from the currently focused input field</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-click_on"><strong>click_on</strong></a>(name, scope
                                <font color="#909090">=&lt;selenium.webdriver.chrome.webdriver.WebDriver (session="a136fb743ccf4a4897a8798df9f65044")&gt;</font>)</dt>
                            <dd>
                                <br><tt>Clicks on the element with specified text.
                                    <br> Preference is in the following order: anchor links, buttons, input placeholders, and then remaining element from the top of the page
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> name (string) : the text of what to click on
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> scope (WebElement): which element to search inside (default driver which is the entire page)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-click_on_broadcast_component"><strong>click_on_broadcast_component</strong></a>(text, component_number
                                <font color="#909090">=None</font>)</dt>
                            <dd>
                                <br><tt>Clicks on the text of a particular broadcast component
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> text: the text of which to click on
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> component_number (string): the component number (from top to bottom starting from 1)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-click_on_broadcast_title"><strong>click_on_broadcast_title</strong></a>()</dt>
                            <dd>
                                <br><tt>Clicks on the edit broadcast title icon</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-close_browser"><strong>close_browser</strong></a>()</dt>
                            <dd>
                                <br><tt>Closes the currently running browser</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-close_help_popup"><strong>close_help_popup</strong></a>()</dt>
                            <dd>
                                <br><tt>Closes messenger help popup</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-close_menu"><strong>close_menu</strong></a>(x)</dt>
                            <dd>
                                <br><tt>Closes the xth menu (from top to down including submenus and nested menus) (from persistent menu page)
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> x (string) : number of the menu from top to bottom (starting from 1)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-delete_broadcast_templates"><strong>delete_broadcast_templates</strong></a>()</dt>
                            <dd>
                                <br><tt>Deletes all broadcast templates from templates page</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-delete_poll_templates"><strong>delete_poll_templates</strong></a>()</dt>
                            <dd>
                                <br><tt>Deletes all poll templates from templates page</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-delete_survey_templates"><strong>delete_survey_templates</strong></a>()</dt>
                            <dd>
                                <br><tt>Deletes all survey templates from templates page</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-download_opdashboard_csv"><strong>download_opdashboard_csv</strong></a>()</dt>
                            <dd>
                                <br><tt>Downloads csv of users (in Operational Dashboard)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-download_phone_csv"><strong>download_phone_csv</strong></a>()</dt>
                            <dd>
                                <br><tt>Downloads csv of phone numbers (in Invite using Phone Numebers)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-gallery_next"><strong>gallery_next</strong></a>()</dt>
                            <dd>
                                <br><tt>Goes to the next page of the gallery component</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-gallery_prev"><strong>gallery_prev</strong></a>()</dt>
                            <dd>
                                <br><tt>Goes to the previous page of the gallery component</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-gallery_upload"><strong>gallery_upload</strong></a>(page_number
                                <font color="#909090">=None</font>)</dt>
                            <dd>
                                <br><tt>Uploads a file to a particular page in a gallery component (in broadcast creation)
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> page_number (string) : the page number which to upload a file
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-login"><strong>login</strong></a>(account_type
                                <font color="#909090">='buyer'</font>)</dt>
                            <dd>
                                <br><tt>Logs in a user of a particular account type (from initial login screen of KiboPush)
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> account_type (string) : could be 'agent', 'admin', 'buyer' or 'individual' (default 'buyer')
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-logout"><strong>logout</strong></a>()</dt>
                            <dd>
                                <br><tt>Logs out the currently logged in user</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-num_of_broadcast_components"><strong>num_of_broadcast_components</strong></a>()</dt>
                            <dd>
                                <br><tt>Returns the number of broadcast components currently being used</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-open_facebook"><strong>open_facebook</strong></a>(account_type
                                <font color="#909090">='buyer'</font>)</dt>
                            <dd>
                                <br><tt>Opens Facebook account for a given account type
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> account_type (string): could be 'agent', 'admin', 'buyer' or 'individual' (default 'buyer')
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-open_kibopush"><strong>open_kibopush</strong></a>()</dt>
                            <dd>
                                <br><tt>Opens staging.kibopush.com</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-open_new_window"><strong>open_new_window</strong></a>()</dt>
                            <dd>
                                <br><tt>Opens a new chrome window</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-press_enter"><strong>press_enter</strong></a>()</dt>
                            <dd>
                                <br><tt>Presses enter on the currently focused element</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-press_tab"><strong>press_tab</strong></a>(times_to_press
                                <font color="#909090">='1'</font>)</dt>
                            <dd>
                                <br><tt>Presses tab the specified number of times
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> times_to_press (string): number of times to press tab (default '1')
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-remove_autoposting"><strong>remove_autoposting</strong></a>()</dt>
                            <dd>
                                <br><tt>Removes the first autoposting channel</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-remove_broadcast_component"><strong>remove_broadcast_component</strong></a>(component_number
                                <font color="#909090">=None</font>)</dt>
                            <dd>
                                <br><tt>Removes a particular broadcast component
                                    <br>  </tt><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> component_number (string): the component number (from top to bottom starting from 1)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-screenshot"><strong>screenshot</strong></a>(filename)</dt>
                            <dd>
                                <br><tt>Screenshots the webpage
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> filename (string) : name which to save the screenshot file.
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-select_emoji"><strong>select_emoji</strong></a>()</dt>
                            <dd>
                                <br><tt>Selects an emoji and puts it in the input box (Live Chat)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-send_GIF"><strong>send_GIF</strong></a>()</dt>
                            <dd>
                                <br><tt>Sends a GIF (Live Chat)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-send_broadcast_templates"><strong>send_broadcast_templates</strong></a>()</dt>
                            <dd>
                                <br><tt>Sends all broadcast templates</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-send_sticker"><strong>send_sticker</strong></a>()</dt>
                            <dd>
                                <br><tt>Sends the first sticker in the sticker menu</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-send_thumbs_up"><strong>send_thumbs_up</strong></a>()</dt>
                            <dd>
                                <br><tt>Sends a thumbs up in Live Chat</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-sidebar_click"><strong>sidebar_click</strong></a>(sidebar_item)</dt>
                            <dd>
                                <br><tt>Clicks on an element with a certain text in the sidebar
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> sidebar_item (string) : the text of the element to click on
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-sidebar_hamburger"><strong>sidebar_hamburger</strong></a>()</dt>
                            <dd>
                                <br><tt>Clicks on the collapse/expand icon at the top of the sidebar</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-upload"><strong>upload</strong></a>(type, wait_time
                                <font color="#909090">=10</font>, scope
                                <font color="#909090">=&lt;selenium.webdriver.chrome.webdriver.WebDriver (session="a136fb743ccf4a4897a8798df9f65044")&gt;</font>)</dt>
                            <dd>
                                <br><tt>Uploads a file to the first file input component on the page
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> type (string) : can be 'image', 'audio', 'video', 'file'
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> wait_time (int): number of seconds to wait after hitting upload (default 10 seconds)
                                    <br> scope (WebElement): which element to search inside (default driver which is the entire page)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_GIF_sent"><strong>verify_GIF_sent</strong></a>(gif_ID)</dt>
                            <dd>
                                <br><tt>Verifies whether the GIF was sent
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> gid_ID: the id of the GIF
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_alert"><strong>verify_alert</strong></a>()</dt>
                            <dd>
                                <br><tt>Checks if a successful alert is being shown</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_broadcast_templates_table"><strong>verify_broadcast_templates_table</strong></a>()</dt>
                            <dd>
                                <br><tt>Verifies whether there are entries in broadcast templates (in templates page)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_failure"><strong>verify_failure</strong></a>()</dt>
                            <dd>
                                <br><tt>Checks if a failure alert is being shown</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_poll_templates_table"><strong>verify_poll_templates_table</strong></a>()</dt>
                            <dd>
                                <br><tt>Verifies whether there are entries in poll templates (in templates page)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_sticker_sent"><strong>verify_sticker_sent</strong></a>(sticker_ID)</dt>
                            <dd>
                                <br><tt>Verifies whether the sticker was sent
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> gid_ID: the id of the sticker
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_survey_templates_table"><strong>verify_survey_templates_table</strong></a>()</dt>
                            <dd>
                                <br><tt>Verifies whether there are entries in survey templates (in templates page)</tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-verify_table"><strong>verify_table</strong></a>(scope
                                <font color="#909090">=&lt;selenium.webdriver.chrome.webdriver.WebDriver (session="a136fb743ccf4a4897a8798df9f65044")&gt;</font>)</dt>
                            <dd>
                                <br><tt>Verifies if the table element has entries
                                    <br>  
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> 
                                    <br> scope (WebElement): which element to search inside (default driver which is the entire page)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-wait"><strong>wait</strong></a>(wait_time
                                <font color="#909090">=1</font>)</dt>
                            <dd>
                                <br><tt>Suspends execution for the given number of seconds
                                    </tt><br><br><u><i>Keyword Arguments:</i></u><br>
                                    <br><tt> wait_time -- number of seconds to wait (default 1.0)
                                </tt><br>
                            </dd>
                        
***

</dl>
                        <dl>
                            <dt><a name="-write"><strong>write</strong></a>(text)</dt>
                            <dd>
                                <br><tt>writes text on the currently selected element
                                    <br>  
                                    </tt><br><br><u><i>Parameters:</i></u><br>
                                    <br><tt> 
                                    <br> text (string): the text to write
                                </tt><br>
                            </dd>
                        
***

</dl>
                    </td>
                </tr>
            </table>
            <p>
                <table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
                    <tr bgcolor="#55aa55">
                        <td colspan=3 valign=bottom> 
                            <br>
                            <font color="#ffffff" face="helvetica, arial"><big><strong>Data</strong></big></font>
                        </td>
                    </tr>
                    <tr>
                        <td bgcolor="#55aa55">
                            <br><tt>      </tt><br>
                        </td>
                        <td> </td>
                        <td width="100%"><strong>WAIT_TIME</strong> = 1
                            <br>
                            <strong>chrome_options</strong> = &lt;selenium.webdriver.chrome.options.Options object&gt;
                            <br>
                            <strong>driver</strong> = &lt;selenium.webdriver.chrome.webdriver.WebDriver (session="a136fb743ccf4a4897a8798df9f65044")&gt;
                            <br>
                            <strong>prefs</strong> = {'profile.default_content_setting_values.notifications': 2}</td>
                    </tr>
                </table>
</body>

</html>