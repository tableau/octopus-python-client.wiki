How to use Octopus python client as a convenient library to do a lot of Octopus operation through its restful APIs; behind is hundreds of lines of code saving: request payload setup, error handling, space handling, json to dict, json to list, filtering, search; why can we get the stats by using just tens of lines of code and how can I get a lot of Octopus things done in a few hours;

# Major data payloads for the Octopus APIs
## list of items (list)
[list of projects](https://demo.octopus.com/api/projects)

## single item (dictionary)
[single project](https://demo.octopus.com/api/projects/Projects-901)

# Common functions
* [http request](https://github.com/tableau/octopus-python-client/blob/master/src/octopus_python_client/utilities/send_requests_to_octopus.py)
* [get_list_spaces](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L300)
* [get_one_type_ignore_error](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L414)
* [get_list_items_from_all_items](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L713)
* [get_single_item_by_name](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L573)
* [get_single_item_by_name_or_id](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L650)
* [put_single_item](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L748)
* [delete_single_item_by_name_or_id](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L830)
* [request_octopus_item](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L985) for non-standard format APIs like [events with parameters](https://demo.octopus.com/api/events?projects=Projects-901&from=2020-04-13&spaces=all&includeSystem=false)
* [get_item_id_by_name](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L999)
* [get_list_variables_by_set_name_or_id](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L1003)
* [get_list_from_one_type](https://github.com/tableau/octopus-python-client/blob/c73f0ca4367c30aa2c5e5fc20fff14957033a532/src/octopus_python_client/common.py#L1015)
* [clone_project](https://github.com/tableau/octopus-python-client/blob/576f2664beba4fe087f423ee6906016fef15f275/src/octopus_python_client/projects.py#L35)
* [delete_project](https://github.com/tableau/octopus-python-client/blob/576f2664beba4fe087f423ee6906016fef15f275/src/octopus_python_client/projects.py#L82)

