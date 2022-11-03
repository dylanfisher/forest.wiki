## Sortable table rows

If your model has a `position` attribute you can enable drag-to-reorder in a Forest table.

```erb
<%# views/admin/projects/_table.html.erb %>
<table class="forest-table table table-striped table-sm" <%= sortable_table_attributes(records: records, pagy: pagy) %>>
  <thead>
    <tr>
      <th width="1">Position</th>
    </tr>
  </thead>
  <tbody>
    <% records.each do |project| %>
      <tr class="sortable-row" data-record-id="<%= type_family_group.id %>">
        <td><%= sortable_table_field records: records, position: project.position %></td>
      </tr>
    <% end %>
  </tbody>
</table>
```