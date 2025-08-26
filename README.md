#!/usr/bin/env ruby
# frozen_string_literal: true
#
# bookmarks.rb — Simple YAML-backed Bookmark Manager (CLI)
# Usage:
#   ruby bookmarks.rb init
#   ruby bookmarks.rb add <name> <url> [tag1,tag2]
#   ruby bookmarks.rb list
#   ruby bookmarks.rb show <name>
#   ruby bookmarks.rb open <name>
#   ruby bookmarks.rb delete <name>
#   ruby bookmarks.rb search <term>
#   ruby bookmarks.rb tag <name> add|remove <tag>
#   ruby bookmarks.rb export <file.json|file.yaml>
#
require 'yaml'
require 'json'
require 'time'
require 'uri'

STORE = File.join(Dir.pwd, 'bookmarks.yml')

def load_store
  return {} unless File.exist?(STORE)
  YAML.load_file(STORE) || {}
rescue => e
  abort "Failed loading store: #{e}"
end

def save_store(data)
  File.write(STORE, data.to_yaml)
end

def ensure_store
  return if File.exist?(STORE)
  save_store({})
  puts "Initialized empty store at #{STORE}"
end

def safe_name(name)
  name.strip
end

def validate_url(url)
  uri = URI.parse(url)
  %w[http https].include?(uri.scheme)
rescue
  false
end

def add_bookmark(name, url, tags=[])
  ensure_store
  store = load_store
  name = safe_name(name)
  abort "Invalid name" if name.empty?
  abort "Invalid URL" unless validate_url(url)

  store[name] = {
    'url' => url,
    'tags' => tags.map(&:strip).reject(&:empty?),
    'created_at' => Time.now.utc.iso8601,
    'updated_at' => Time.now.utc.iso8601
  }
  save_store(store)
  puts "Saved '#{name}' => #{url}"
end

def list_bookmarks
  store = load_store
  if store.empty?
    puts "(no bookmarks)"
    return
  end
  puts "Bookmarks (#{store.size}):"
  store.each do |name, entry|
    tags = entry['tags']&.join(', ')
    puts "- #{name} | #{entry['url']}#{tags && !tags.empty? ? " | tags: #{tags}" : ''}"
  end
end

def show_bookmark(name)
  store = load_store
  entry = store[name]
  abort "No bookmark named '#{name}'" unless entry
  puts "Name: #{name}"
  puts "URL : #{entry['url']}"
  puts "Tags: #{(entry['tags'] || []).join(', ')}"
  puts "Created: #{entry['created_at']}"
  puts "Updated: #{entry['updated_at']}"
end

def delete_bookmark(name)
  store = load_store
  abort "No bookmark named '#{name}'" unless store.key?(name)
  print "Delete '#{name}'? (y/N): "
  ans = STDIN.gets.to_s.strip.downcase
  abort "Canceled." unless ans == 'y'
  store.delete(name)
  save_store(store)
  puts "Deleted '#{name}'."
end

def open_bookmark(name)
  store = load_store
  entry = store[name]
  abort "No bookmark named '#{name}'" unless entry
  url = entry['url']
  # cross-platform open
  cmd = case RUBY_PLATFORM
        when /darwin/ then "open #{Shellwords.escape(url)}"
        when /mswin|mingw|cygwin/ then "start #{Shellwords.escape(url)}"
        else "xdg-open #{Shellwords.escape(url)}"
        end
  system(cmd)
end

def search_bookmarks(term)
  store = load_store
  results = store.select do |name, entry|
    name.downcase.include?(term.downcase) ||
      entry['url'].downcase.include?(term.downcase) ||
      (entry['tags'] || []).any? { |t| t.downcase.include?(term.downcase) }
  end
  if results.empty?
    puts "No results for '#{term}'."
    return
  end
  results.each { |n, e| puts "- #{n} | #{e['url']} | tags: #{(e['tags']||[]).join(', ')}" }
end

def tag_action(name, action, tag)
  store = load_store
  entry = store[name] or abort "No bookmark named '#{name}'"
  tags = entry['tags'] || []
  case action
  when 'add'
    tags << tag unless tags.include?(tag)
  when 'remove'
    tags.delete(tag)
  else
    abort "Unknown tag action: #{action}"
  end
  entry['tags'] = tags
  entry['updated_at'] = Time.now.utc.iso8601
  save_store(store)
  puts "Updated tags for '#{name}': #{tags.join(', ')}"
end

def export_store(path)
  store = load_store
  case File.extname(path).downcase
  when '.json'
    File.write(path, JSON.pretty_generate(store))
  when '.yml', '.yaml'
    File.write(path, store.to_yaml)
  else
    abort "Unknown export format. Use .json or .yml"
  end
  puts "Exported to #{path}"
end

# ---------- CLI ----------
cmd = ARGV.shift

require 'shellwords' unless defined?(Shellwords)

case cmd
when 'init'
  ensure_store
when 'add'
  name = ARGV.shift or abort "Usage: add <name> <url> [tag1,tag2]"
  url  = ARGV.shift or abort "Usage: add <name> <url> [tag1,tag2]"
  tags = ARGV.shift ? ARGV.shift.split(',') : []
  add_bookmark(name, url, tags)
when 'list'
  list_bookmarks
when 'show'
  name = ARGV.shift or abort "Usage: show <name>"
  show_bookmark(name)
when 'delete'
  name = ARGV.shift or abort "Usage: delete <name>"
  delete_bookmark(name)
when 'open'
  name = ARGV.shift or abort "Usage: open <name>"
  open_bookmark(name)
when 'search'
  term = ARGV.shift or abort "Usage: search <term>"
  search_bookmarks(term)
when 'tag'
  name = ARGV.shift or abort "Usage: tag <name> add|remove <tag>"
  action = ARGV.shift or abort "Usage: tag <name> add|remove <tag>"
  tag = ARGV.shift or abort "Usage: tag <name> add|remove <tag>"
  tag_action(name, action, tag)
when 'export'
  path = ARGV.shift or abort "Usage: export <file.json|file.yml>"
  export_store(path)
else
  puts <<~USAGE
    Bookmark Manager CLI
    Usage:
      ruby bookmarks.rb init
      ruby bookmarks.rb add <name> <url> [tag1,tag2]
      ruby bookmarks.rb list
      ruby bookmarks.rb show <name>
      ruby bookmarks.rb open <name>
      ruby bookmarks.rb delete <name>
      ruby bookmarks.rb search <term>
      ruby bookmarks.rb tag <name> add|remove <tag>
      ruby bookmarks.rb export <file.json|file.yml>
  USAGE
end
