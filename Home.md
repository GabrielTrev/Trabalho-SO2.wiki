3 - Estrutura de Dados 

O Pipe possui uma estrutura essencial, ```pipe_inode_info``` , que faz parte das estruturas dos arquivos de Pipe, como por exemplo o inode.
Abaixo, temos a implementação dessa estrutura:

```c
struct pipe_inode_info {
	struct mutex mutex;
	wait_queue_head_t wait;
	unsigned int nrbufs, curbuf, buffers;
	unsigned int readers;
	unsigned int writers;
	unsigned int files;
	unsigned int waiting_writers;
	unsigned int r_counter;
	unsigned int w_counter;
	struct page *tmp_page;
	struct fasync_struct *fasync_readers;
	struct fasync_struct *fasync_writers;
	struct pipe_buffer *bufs;
	struct user_struct *user;
};
```
Em destacando as variáveis dessa estrutura, temos em um primeiro caso a ```mutex```, que é utilizada para garantir exclusão mútua tanto na escrita, quanto na leitura do Pipe. Para realizar essas tarefas temos algumas funções, com destaque na ```void pipe_lock(struct pipe_inode_info *pipe)``` e ```void pipe_unlock(struct pipe_inode_info *pipe)```, que recebe a referência para o Pipe e altera o mutex. 

```c
void pipe_lock(struct pipe_inode_info *pipe)
{
	/*
	 * pipe_lock() nests non-pipe inode locks (for writing to a file)
	 */
	pipe_lock_nested(pipe, I_MUTEX_PARENT);
}
EXPORT_SYMBOL(pipe_lock);

void pipe_unlock(struct pipe_inode_info *pipe)
{
	if (pipe->files)
		mutex_unlock(&pipe->mutex);
}
EXPORT_SYMBOL(pipe_unlock);
```
