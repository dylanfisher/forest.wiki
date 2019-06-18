## Points of Interest

Add points of interest to media items that allow background images to be positioned according to a central point on the image. 

`bin/rails generate migration AddPointOfInterestToMediaItems point_of_interest_x:float point_of_interest_y:float`

```ruby
# db/migrate/20190508182450_add_point_of_interest_to_media_items.rb

class AddPointOfInterestToMediaItems < ActiveRecord::Migration[6.0]
  def change
    add_column :media_items, :point_of_interest_x, :float, default: 50
    add_column :media_items, :point_of_interest_y, :float, default: 50
  end
end
```

Set the background image's style in your views

```erb
<%= content_tag :div, style: "background-image: #{@media_item.attachment.url(:medium)}; background-position: #{@media_item.point_of_interest_x}% #{@media_item.point_of_interest_y}%;" %>
```