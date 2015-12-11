Just write name of bind parameter:
`bind_parameters:
    -
        name: organization_id`
In case when you define bind parameter without name
`bind_parameters:
    - organization_id`
then it will not be passed in url parameters on entity view page with enabled entity pagination.