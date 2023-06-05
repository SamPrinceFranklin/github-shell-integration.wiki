# GitHub API Data Retrieval Script

This script allows users to communicate with the GitHub API and retrieve information. It is written in Bash and provides a convenient way to interact with the GitHub API using a GitHub token and a REST API endpoint.

## Usage

To use this script, please follow the instructions below:

1. Ensure that you have a valid GitHub token. If you don't have one, you can generate it from your GitHub account settings.
2. Provide the GitHub token and the REST API endpoint as input when executing the script.

```
bashCopy code$ ./script.sh [your GitHub token] [REST expression]
```

## Script Details

* **Author:** Sam Prince Franklin K
* **Version:** v1

## Dependencies

This script requires the following dependencies:

* `curl`: Command-line tool for making HTTP requests.

## Functionality

The script performs the following steps to retrieve data from the GitHub API:

1. **Argument Validation**: The script checks if the required arguments (GitHub token and REST expression) are provided. If not, it displays the correct usage and exits. This ensures that users provide the necessary information before executing the script.

```
bashCopy code# Check if the required arguments are provided
if [ ${#@} -lt 2 ]; then
    echo "Usage: $0 [your GitHub token] [REST expression]"
    exit 1;
fi
```

2. **Variable Assignment**: The provided arguments (GitHub token and REST expression) are assigned to the respective variables (`GITHUB_TOKEN` and `GITHUB_API_REST`). These variables will be used later to construct the API URL and authenticate the API requests.

```
bashCopy code# Assign the arguments to variables
GITHUB_TOKEN=$1
GITHUB_API_REST=$2
```

3. **GitHub API Header**: The script sets the GitHub API header for specifying the response format (`GITHUB_API_HEADER_ACCEPT`). It uses the `Accept` header with the value `application/vnd.github.v3+json`. This ensures that the API response is returned in the JSON format, which is commonly used for data interchange.

```
bashCopy code# Set the GitHub API header for specifying the response format
GITHUB_API_HEADER_ACCEPT="Accept: application/vnd.github.v3+json"
```

4. **Temporary File Creation**: A temporary file is created to store the API response. The `mktemp` command is used to create a unique temporary file with a randomly generated name. The file path is stored in the `TMPFILE` variable. This file will be used to store the API response temporarily.

```
bashCopy code# Create a temporary file to store the API response
temp=`basename $0`
TMPFILE=`mktemp /tmp/${temp}.XXXXXX` || exit 1
```

5. **REST API Call Function**: The script defines a function named `rest_call` that makes a REST API call to GitHub and stores the response in the temporary file. The function takes an API URL as an argument and uses the `curl` command to make the request. The API URL is constructed by appending the provided REST expression to the base GitHub API URL. The GitHub API header and the provided GitHub token are included in the request headers for authentication and response formatting.

```
bashCopy code# Function to make a REST API call to GitHub and store the response in the temporary file
function rest_call {
    curl -s $1 -H "${GITHUB_API_HEADER_ACCEPT}" -H "Authorization: token $GITHUB_TOKEN" >> $TMPFILE
}
```

6. **Pagination Check**: The script checks if the API response uses pagination by examining the `Link` header in the response. It sends a HEAD request to the API endpoint using the `curl` command and retrieves the `Link` header from the response headers. The `grep` and `sed` commands are used to extract the last page number from the `Link` header. If pagination is detected, the last page number is stored in the `last_page` variable.

```
bashCopy code# Check if the result uses pagination by examining the Link header in the API response
last_page=`curl -s -I "https://api.github.com${GITHUB_API_REST}" -H "${GITHUB_API_HEADER_ACCEPT}" -H "Authorization: token $GITHUB_TOKEN" | grep '^Link:' | sed -e 's/^Link:.*page=//g' -e 's/>.*$//g'`
```

7. **API Call**: If the API response is not paginated (single page), the script makes a single REST API call using the provided REST API endpoint. It calls the `rest_call` function with the constructed API URL to fetch the data. The function appends the API response to the temporary file.

```
bashCopy code# No pagination - this result has only one page
rest_call "https://api.github.com${GITHUB_API_REST}"
```

8. **Pagination Handling**: If the API response is paginated, the script makes multiple REST API calls to retrieve data from all pages. It uses a `for` loop to iterate from page 1 to the last page number obtained earlier. For each page, it constructs a new API URL by appending the `page` parameter to the original REST expression. The `rest_call` function is called for each page to fetch the data and append it to the temporary file.

```
bashCopy code# Pagination detected - this result is on multiple pages
for p in `seq 1 $last_page`; do
    rest_call "https://api.github.com${GITHUB_API_REST}?page=$p"
done
```

9. **API Response Display**: Finally, the script displays the contents of the temporary file (API response) using the `cat` command. This will output the retrieved data from the GitHub API to the console.

```
bashCopy code# Display the contents of the temporary file (API response)
cat $TMPFILE
```

## Usage in DevOps

This script can be utilized in DevOps workflows for various purposes, including but not limited to:

* Retrieving information about GitHub repositories, branches, commits, issues, pull requests, etc.
* Automating tasks related to managing GitHub repositories, such as creating or updating issues, adding or modifying labels, and more.
* Integrating with other tools or scripts to perform actions based on the retrieved GitHub API data.
* Building custom GitHub monitoring or reporting systems by collecting and processing data from the API.
* Incorporating GitHub data into CI/CD pipelines for making informed decisions or triggering actions based on specific conditions.

By leveraging this script, DevOps teams can efficiently interact with the GitHub API and integrate GitHub-related functionalities into their automation and deployment processes.

## License

This script is licensed under the [MIT License](https://chat.openai.com/LICENSE).