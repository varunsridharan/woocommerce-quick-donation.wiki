#List of user callable  functions

* `wcqd_project_limit` [To Get Projects Min & Max Limit]
* `wcqd_get_project_from_order` [To Get The Project ID From Order]
* `wcqd_get_project_name` [To Get The Project Title From Donation]

### wcqd_project_limit
    /**
     * To Get Projects Min & Max Limit
     * @param  [int] [$project_id = 0] [Post id of the donation project]
     * @param  [int] [$type = 'min']   [use min / max to get the limit]
     * @return [int] [return limit value]
     */

### wcqd_get_project_from_order
    /**
     * Returns Project ID From Order ID
     * @param  [int] [$order_id = ''] [pass the order id to get the project id]
     * @return int / boolean  [returns project id if exist or returns false]
     */

### wcqd_get_project_name
    /**
     * Returns Project Title From Order ID
     * @param  [int] [$order_id = ''] [pass the order id to get the project title]
     * @return int / boolean  [returns project id if exist or returns false]
     */