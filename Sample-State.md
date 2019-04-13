``` js
{
    entities: {
        trucks: {
            1: {
                id: 1,
                name: 'Truck 1',
                truck_start: 6,
                truck_end: 18,
                jobs: [1,3]
            },
            2: {
                id: 2,
                name: 'Truck 2'
                truck_start: 6,
                truck_end: 18,
                jobs: [2]
            }
        },
        jobs: {
            1: {
                id: 1,
                name_of_user: 'Jane Doe',
                date_of_move: '2019-04-15'
                start_time: 6,
                est_end_time: 10,
                truck_id: 1
            },
            2: {
                id: 2,
                name_of_user: 'John Smith',
                date_of_move: '2019-04-15',
                start_time: 7,
                est_end_time: 14,
                truck_id: 2
            },
            3: {
                id: 3,
                name_of_user: 'Betty Sue',
                date_of_move: '2019-04-15',
                start_time: 12,
                est_end_time: 16,
                truck_id: 1
            }
        }
    },
    errors: {
        truck: [],
        job: []
    }
}

```