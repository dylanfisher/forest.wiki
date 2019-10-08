## `has_many` sorted by position

```ruby
# rails g forest:block AccordionBlock

class AccordionBlock < BaseBlock
  has_many :accordion_block_items, -> { order(:position) }, dependent: :destroy, inverse_of: :accordion_block
  accepts_nested_attributes_for :accordion_block_items, reject_if: :all_blank, allow_destroy: true

  def self.permitted_params
    [
      accordion_block_items_attributes:
        [:_destroy, :id, :position, :title, :text]
    ]
  end
end
```

```ruby
# rails g model AccordionBlockItem accordion_block:references position:integer title:string text:text

class AccordionBlockItem < ApplicationRecord
  belongs_to :accordion_block, inverse_of: :accordion_block_items, touch: true
end
```

```erb
<%# app/views/blocks/accordion_block/_edit.html.erb %>

<div class="sortable-field-set">
  <%= f.simple_fields_for :accordion_block_items do |record| %>
    <%= render 'blocks/accordion_block/accordion_block_item_fields', f: record %>
  <% end %>
  <%= link_to_add_association 'Add item', 
                              f, 
                              :accordion_block_items, 
                              partial: 'blocks/accordion_block/accordion_block_item_fields',
                              class: 'btn btn-default',
                              data: {
                                association_insertion_node: 'this',
                                association_insertion_method: 'before'
                              } %>
</div>
```

```erb
<%# /app/views/blocks/accordion_block/_accordion_block_item_fields.html.erb %>

<div class="nested-fields sortable-field">
  <div class="panel panel-default">
    <div class="panel-heading sortable-field-set__handle">
      <h3 class="panel-title">
        <%= f.object.try(:title).presence || 'Accordion item' %>
      </h3>
    </div>
    <div class="panel-body">
      <div class="row">
        <div class="col-sm-6">
          <%= f.input :title %>
        </div>
        <div class="col-sm-6">
          <%= f.input :text, markdown: true %>
        </div>
      </div>
      <br>
      <%= link_to_remove_association 'Remove accordion item', f, class: 'btn btn-default' %>
    </div>
  </div>
  <div class="sortable-field-set__position">
    <%= f.input :position, as: :hidden %>
  </div>
</div>
```