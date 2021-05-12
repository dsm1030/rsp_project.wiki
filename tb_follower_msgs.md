# tb_follower_msgs
This is a package of a few customized ros messages

### 1. ar_tag.msg
```
bool    new_data
float64 polar_th
float64 polar_r
float64 heading 
```
### 2. follow_distance_goal.msg
```
float64 goal_dist 
```
### 3. follow_result.msg
```
string result_code 
```
### 4. follow_status_feedback.msg
```
string  fb_code
float64 linear_vel
float64 angular_vel
float64 cur_dist
float64 cur_ang 
```
